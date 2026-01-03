# 🚀 Query Execution Optimization in Spark SQL

![Apache Spark](https://img.shields.io/badge/Apache%20Spark-FF9900?style=for-the-badge&logo=apachespark&logoColor=white)
![Apache Hadoop](https://img.shields.io/badge/Apache%20Hadoop-66CCFF?style=for-the-badge&logo=apachehadoop&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=java&logoColor=white)
![Scala](https://img.shields.io/badge/Scala-DC322F?style=for-the-badge&logo=scala&logoColor=white)


A system level optimization approach to improve **Spark SQL query performance** by reducing disk I/O and eliminating redundant intermediate data processing.

---

## 📌 Overview

Big data workloads often suffer from **slow query execution** due to excessive disk read/write operations during shuffle phases.
This project proposes an **SSO (Spark SQL Optimization)** approach that enhances performance using **in memory caching** and **cost based task merging**.

---

## 🎯 Key Objectives

* ⚡ Reduce random **disk I/O** during query execution
* 🧠 Cache **intermediate shuffle data in memory**
* 🔁 Eliminate **redundant read/write operations**
* 📈 Improve overall **query execution time & resource utilization**

---

## 🏗️ System Architecture (High Level)

* Built on Spark’s **master–worker architecture**
* Adds optimization layers **on top of Spark SQL**
* Works transparently with existing Spark components

---

## 🧩 Core Components

### 🧠 Intermediate Data Cache Layer

* Stores **shuffle intermediate data in memory** instead of disk
* Reduces expensive disk access during shuffle stages
* Dynamically allocates memory based on **HDFS block size**

### 🔍 Query Pre Analysis Module

* Estimates intermediate data size before execution
* Uses query structure (projection, selection, aggregation, joins)
* Efficient join size estimation using **histogram based overlap**

### 🔄 Cost Based Correlation Merging

* Identifies tasks producing **similar intermediate data**
* Merges tasks only if **write savings > extra read cost**
* Uses a cost model

---

## 📊 Evaluation Strategy

* 📦 **Benchmark**: TPC-H (industry standard decision support workload)
* ⏱️ **Metrics**:

  * Query execution time
  * Resource utilization
* 🧪 **Workload**:

  * Queries
  * Scaled datasets (GB level)

---

## 🖥️ Experimental Setup

* **Cluster**:

  * 1 Master + 10 Worker nodes
  * 64 GB RAM per node
* **Software Stack**:

  * Apache Spark 2.0.1
  * Hadoop 2.6
  * Java 8, Scala
  * CentOS Linux

---

## 📈 Results Summary

* 🚀 Significant reduction in **query execution time**
* 💾 Lower **disk I/O** during shuffle phases
* 🔄 Correlation merging outperformed:

  * Original Spark SQL
  * Spark SQL with only caching
* 📊 Best improvements seen in queries with **large intermediate data**

---

## ✅ Conclusion

The proposed **SSO system** effectively improves Spark SQL performance by:

* Minimizing disk access through caching
* Eliminating redundant intermediate data writes
* Optimizing execution using cost based task merging

This makes Spark SQL **more efficient and scalable** for large scale analytical workloads.

---

## 📚 Reference

* Ji, X., Zhao, M., Zhai, M., & Wu, Q. (2020). *Query Execution Optimization in Spark SQL*. Scientific Programming. https://doi.org/10.1155/2020/6364752
