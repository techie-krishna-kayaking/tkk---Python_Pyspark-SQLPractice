<h1 align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Apache%20Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white" />
  <img src="https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white" />
  <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white" />
</h1>

<h1 align="center">🚀 Python + PySpark & SQL — Interview Handbook</h1>

<p align="center">
  <i>The most comprehensive, hands-on, side-by-side reference for Python, Spark SQL,<br/>
  and the PySpark DataFrame API — built for real Data Engineering interviews.</i>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Topics-150%2B%20Interview%20Questions-brightgreen?style=flat-square" />
  <img src="https://img.shields.io/badge/Files-24%20Executable%20Scripts-blue?style=flat-square" />
  <img src="https://img.shields.io/badge/Platform-Databricks%20Ready-FF3621?style=flat-square&logo=databricks&logoColor=white" />
  <img src="https://img.shields.io/badge/Level-Beginner%20→%20Senior-orange?style=flat-square" />
</p>

---

<p align="center">
  <b>Created by Krishna Kayaking</b>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/krishnakayaking/"><img src="https://img.shields.io/badge/LinkedIn-Krishna_Kayaking-0A66C2?style=flat-square&logo=linkedin" /></a>&nbsp;
  <a href="https://www.youtube.com/@TechieKrishnaKayaking"><img src="https://img.shields.io/badge/YouTube-Techie_Krishna_Kayaking-FF0000?style=flat-square&logo=youtube" /></a>&nbsp;
  <a href="https://www.techiekrishnakayaking.com/"><img src="https://img.shields.io/badge/Website-techiekrishnakayaking.com-000?style=flat-square&logo=google-chrome&logoColor=white" /></a>&nbsp;
  <a href="https://topmate.io/techie_krishna_kayaking"><img src="https://img.shields.io/badge/Topmate-Book_a_Session-FFCA28?style=flat-square&logo=bookstack&logoColor=black" /></a>&nbsp;
  <a href="https://www.instagram.com/techiekrishnakayaking/"><img src="https://img.shields.io/badge/Instagram-techiekrishnakayaking-E4405F?style=flat-square&logo=instagram&logoColor=white" /></a>&nbsp;
  <a href="https://play.google.com/store/apps/details?id=co.diaz.ycvkc&hl=en_IN"><img src="https://img.shields.io/badge/Play_Store-Download_App-414141?style=flat-square&logo=google-play&logoColor=white" /></a>
</p>

---

## 📖 About This Repository

This is a **two-in-one interview preparation toolkit** covering:

| 📘 Handbook | 🎯 Target Roles | ⚡ Format |
|---|---|---|
| **Python Interview Handbook** | SDE, Data Engineer, Backend, ML Engineer | Executable `.py` files |
| **PySpark SQL vs DataFrame API** | Data Engineer, Spark/Databricks, Big Data, ETL | Databricks-ready `.py` files |

Every concept is shown **twice** — in **Spark SQL** *and* the **PySpark DataFrame API** — because that's exactly how interviewers probe you. The golden rule throughout:

> **SQL first → then the equivalent DataFrame API.**

Each file is packed with:
- ✅ `INTERVIEW Q:` — the exact question an interviewer will ask
- ⚠️ `INTERVIEW TRAP:` — common mistakes that trip up candidates
- 💡 `INTERVIEW TIP:` — best practices that impress interviewers
- 🔄 Side-by-side SQL and DataFrame API code for every operation

---

## 🗂️ Repository Structure

```
tkk---Python_Pyspark+SQLPractice/
│
├── README.md                                          ← You are here
│
├── 📂 Python_Interview_Handbook/
│   ├── 01_Basics.py                                  # Types, operators, strings, control flow
│   ├── 02_Data_Structures.py                         # list, tuple, set, dict, comprehensions
│   ├── 03_Functions.py                               # args, *args/**kwargs, lambda, closures
│   ├── 04_OOP.py                                     # Classes, inheritance, dunder, dataclass
│   ├── 05_Iterators_Generators.py                    # Iterators, generators, yield, itertools
│   ├── 06_Exceptions_and_Context_Managers.py         # try/except, context managers, with
│   ├── 07_Standard_Library.py                        # os, sys, collections, functools, re
│   ├── 08_File_IO_and_Serialization.py               # File I/O, JSON, CSV, pickle
│   ├── 09_Functional_Programming.py                  # map, filter, reduce, partial, compose
│   ├── 10_Concurrency_and_Parallelism.py             # threading, multiprocessing, asyncio
│   ├── 11_Advanced_Python.py                         # Metaclasses, descriptors, slots, GIL
│   └── 12_Interview_Questions.py                     # 100+ curated Q&A + live demos
│
└── 📂 PySpark_SQL_vs_DataFrame_API_Interview_Handbook/
    ├── datasets/
    │   ├── df.csv                                    # Main activity dataset
    │   ├── df1.csv                                   # Secondary dataset (for UNION demos)
    │   ├── cust.csv                                  # Customers (for JOIN demos)
    │   └── prod.csv                                  # Orders/Products (for JOIN demos)
    ├── 01_Basics.py                                  # Read, schema, select, filter, sort, CASE
    ├── 02_Filtering_and_String_Functions.py          # concat, split, regex, trim, soundex
    ├── 03_Aggregations_and_GroupBy.py                # sum/avg/count, PIVOT, CUBE, ROLLUP, SET OPS
    ├── 04_Window_Functions.py                        # row_number, rank, lead/lag, running totals
    ├── 05_Joins.py                                   # Inner/Outer/Semi/Anti/Broadcast/Self joins
    ├── 06_Date_and_Time_Functions.py                 # date_add, datediff, date_format, extract
    ├── 07_Array_Map_Struct.py                        # explode, higher-order fns, nested types
    ├── 08_DataFrame_Operations.py                    # cache, persist, checkpoint, repartition
    ├── 09_File_Formats.py                            # CSV/JSON/Parquet/ORC/Delta, bucketing
    ├── 10_Performance_Optimization.py                # AQE, broadcast, skew, salting, pruning
    ├── 11_Advanced_PySpark.py                        # UDFs, Pandas UDFs, RDDs, accumulators
    └── 12_Interview_Questions.py                     # 150+ Q&A + 15 live demos
```

---

## 📚 PySpark SQL vs DataFrame API — Chapter Breakdown

<table>
  <thead>
    <tr>
      <th>#</th>
      <th>Chapter</th>
      <th>Key Topics</th>
      <th>Interview Weight</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>01</td>
      <td><b>Basics</b></td>
      <td>Reading (CSV/JSON/Parquet/ORC/Delta), Schema, select, filter, cast, CASE WHEN, NULL</td>
      <td>⭐⭐⭐⭐⭐</td>
    </tr>
    <tr>
      <td>02</td>
      <td><b>String Functions</b></td>
      <td>concat, split, regexp, trim, translate, soundex, levenshtein, coalesce</td>
      <td>⭐⭐⭐⭐</td>
    </tr>
    <tr>
      <td>03</td>
      <td><b>Aggregations & GroupBy</b></td>
      <td>sum/avg/count, HAVING, PIVOT, CUBE, ROLLUP, GROUPING SETS, UNION/INTERSECT/EXCEPT</td>
      <td>⭐⭐⭐⭐⭐</td>
    </tr>
    <tr>
      <td>04</td>
      <td><b>Window Functions</b></td>
      <td>row_number, rank, dense_rank, lead, lag, ntile, running totals, Top-N per group</td>
      <td>⭐⭐⭐⭐⭐</td>
    </tr>
    <tr>
      <td>05</td>
      <td><b>Joins</b></td>
      <td>Inner/Left/Right/Full/Cross/Semi/Anti, Broadcast, Self, Non-equi joins</td>
      <td>⭐⭐⭐⭐⭐</td>
    </tr>
    <tr>
      <td>06</td>
      <td><b>Date & Time</b></td>
      <td>date_add, datediff, months_between, date_format, extract (year/month/day), epoch</td>
      <td>⭐⭐⭐⭐</td>
    </tr>
    <tr>
      <td>07</td>
      <td><b>Array, Map & Struct</b></td>
      <td>explode, posexplode, map, struct, flatten, higher-order fns (transform/filter/exists)</td>
      <td>⭐⭐⭐⭐</td>
    </tr>
    <tr>
      <td>08</td>
      <td><b>DataFrame Operations</b></td>
      <td>cache, persist, checkpoint, repartition, coalesce, partitionBy, foreachPartition</td>
      <td>⭐⭐⭐⭐</td>
    </tr>
    <tr>
      <td>09</td>
      <td><b>File Formats & I/O</b></td>
      <td>Parquet vs ORC vs Delta, partitioned writes, bucketing, compression, schema evolution</td>
      <td>⭐⭐⭐⭐⭐</td>
    </tr>
    <tr>
      <td>10</td>
      <td><b>Performance Optimization</b></td>
      <td>AQE, partition pruning, predicate pushdown, skew + salting, DPP, explain plans</td>
      <td>⭐⭐⭐⭐⭐</td>
    </tr>
    <tr>
      <td>11</td>
      <td><b>Advanced PySpark</b></td>
      <td>Python UDF vs Pandas UDF vs built-ins, RDD ops, broadcast variables, accumulators</td>
      <td>⭐⭐⭐⭐</td>
    </tr>
    <tr>
      <td>12</td>
      <td><b>150+ Interview Questions</b></td>
      <td>Full Q&A bank with SQL + DataFrame snippets, best practices, common mistakes + live demos</td>
      <td>⭐⭐⭐⭐⭐</td>
    </tr>
  </tbody>
</table>

---

## 🐍 Python Interview Handbook — Chapter Breakdown

<table>
  <thead>
    <tr>
      <th>#</th>
      <th>Chapter</th>
      <th>Key Topics</th>
      <th>Interview Weight</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>01</td>
      <td><b>Basics</b></td>
      <td>Types, operators, strings, control flow, comprehensions, I/O</td>
      <td>⭐⭐⭐⭐⭐</td>
    </tr>
    <tr>
      <td>02</td>
      <td><b>Data Structures</b></td>
      <td>list, tuple, set, dict, defaultdict, Counter, deque, heapq</td>
      <td>⭐⭐⭐⭐⭐</td>
    </tr>
    <tr>
      <td>03</td>
      <td><b>Functions</b></td>
      <td>args/*args/**kwargs, lambda, closures, decorators, functools</td>
      <td>⭐⭐⭐⭐⭐</td>
    </tr>
    <tr>
      <td>04</td>
      <td><b>OOP</b></td>
      <td>Classes, inheritance, polymorphism, dunder methods, dataclass, ABC</td>
      <td>⭐⭐⭐⭐⭐</td>
    </tr>
    <tr>
      <td>05</td>
      <td><b>Iterators & Generators</b></td>
      <td>__iter__/__next__, yield, yield from, generator expressions, itertools</td>
      <td>⭐⭐⭐⭐</td>
    </tr>
    <tr>
      <td>06</td>
      <td><b>Exceptions & Context Managers</b></td>
      <td>try/except/finally, custom exceptions, contextlib, with statement</td>
      <td>⭐⭐⭐⭐</td>
    </tr>
    <tr>
      <td>07</td>
      <td><b>Standard Library</b></td>
      <td>os, sys, pathlib, collections, functools, itertools, re, datetime</td>
      <td>⭐⭐⭐⭐</td>
    </tr>
    <tr>
      <td>08</td>
      <td><b>File I/O & Serialization</b></td>
      <td>File handling, JSON, CSV, pickle, struct, base64</td>
      <td>⭐⭐⭐</td>
    </tr>
    <tr>
      <td>09</td>
      <td><b>Functional Programming</b></td>
      <td>map, filter, reduce, partial, compose, immutability, pure functions</td>
      <td>⭐⭐⭐⭐</td>
    </tr>
    <tr>
      <td>10</td>
      <td><b>Concurrency & Parallelism</b></td>
      <td>threading, multiprocessing, asyncio, GIL, ThreadPoolExecutor</td>
      <td>⭐⭐⭐⭐⭐</td>
    </tr>
    <tr>
      <td>11</td>
      <td><b>Advanced Python</b></td>
      <td>Metaclasses, descriptors, __slots__, memory model, GIL deep-dive</td>
      <td>⭐⭐⭐⭐</td>
    </tr>
    <tr>
      <td>12</td>
      <td><b>100+ Interview Questions</b></td>
      <td>Full Q&A bank with Pythonic vs non-Pythonic comparisons + live demos</td>
      <td>⭐⭐⭐⭐⭐</td>
    </tr>
  </tbody>
</table>

---

## ☁️ Databricks Setup

The PySpark handbook is fully converted for **Databricks notebooks** — no local Spark installation needed.

**Steps to get started:**

1. **Upload datasets** → Databricks workspace → `Data` → `Add Data` → `DBFS` → upload all 4 CSVs from the `datasets/` folder to:
   ```
   /FileStore/tables/interview_handbook/
   ```

2. **Import a script** → Create a new Python notebook → paste the file content and run cell by cell.

3. **`spark` is pre-configured** — never create or stop a SparkSession in Databricks.

> 💡 **Tip:** Use `display(df)` instead of `df.show()` in Databricks for a richer, interactive table view.

---

## 💡 Key Interview Concepts at a Glance

### PySpark — Must-Know Topics

```
✅ Lazy evaluation & the DAG            ✅ Broadcast join vs Sort-Merge join
✅ Transformations vs Actions           ✅ AQE (Adaptive Query Execution)
✅ Narrow vs Wide transformations       ✅ Partition pruning & predicate pushdown
✅ window functions (row_number, lag)   ✅ Data skew & salting
✅ PIVOT / CUBE / ROLLUP                ✅ Python UDF vs Pandas UDF vs built-ins
✅ Semi join & Anti join                ✅ cache vs persist vs checkpoint
✅ Delta Lake / ACID / time travel      ✅ Parquet vs ORC vs CSV
```

### Python — Must-Know Topics

```
✅ Mutable vs Immutable types           ✅ GIL and its implications
✅ *args / **kwargs                     ✅ threading vs multiprocessing vs asyncio
✅ Decorators & closures                ✅ Generator memory efficiency
✅ Dunder methods (__repr__, __eq__)    ✅ Metaclasses & descriptors
✅ List vs dict vs set time complexity  ✅ Context managers (with / __enter__)
✅ yield vs return                      ✅ functools (partial, lru_cache, reduce)
```

---

## 🗂️ Datasets

All PySpark examples use **4 small, consistent CSV files** stored in `datasets/`:

| File | Description | Used For |
|---|---|---|
| `df.csv` | Fitness activities (id, name, category, calories, city, tags…) | Most chapters |
| `df1.csv` | Secondary activity dataset | UNION / INTERSECT / EXCEPT |
| `cust.csv` | Customers (cust_id, cust_name, city…) | All JOIN chapters |
| `prod.csv` | Orders/Products (cust_id, product, amount…) | All JOIN chapters |

> Intentional design: `cust_id` 106–108 have no orders; order `cust_id` 109 has no customer — so every join type (inner, left, right, full, semi, anti) produces a visibly different result.

---

## 🎯 Who Is This For?

- 👨‍💻 **Data Engineers** preparing for Databricks, Spark, AWS/Azure/GCP, and lakehouse interviews
- 🐍 **Python Developers** brushing up for SDE / backend / ML engineering rounds
- 🎓 **Students** building a strong foundation from beginner to senior level
- 🔁 **Career switchers** moving into data engineering from analytics or software

---

## ⭐ Support

If this helped you land your next role, please **star the repo** and share it with your network!

---

<p align="center">
  <b>Created by Krishna Kayaking</b>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/krishnakayaking/"><img src="https://img.shields.io/badge/LinkedIn-Krishna_Kayaking-0A66C2?style=flat-square&logo=linkedin" /></a>&nbsp;
  <a href="https://www.youtube.com/@TechieKrishnaKayaking"><img src="https://img.shields.io/badge/YouTube-Techie_Krishna_Kayaking-FF0000?style=flat-square&logo=youtube" /></a>&nbsp;
  <a href="https://www.techiekrishnakayaking.com/"><img src="https://img.shields.io/badge/Website-techiekrishnakayaking.com-000?style=flat-square&logo=google-chrome&logoColor=white" /></a>&nbsp;
  <a href="https://topmate.io/techie_krishna_kayaking"><img src="https://img.shields.io/badge/Topmate-Book_a_Session-FFCA28?style=flat-square&logo=bookstack&logoColor=black" /></a>&nbsp;
  <a href="https://www.instagram.com/techiekrishnakayaking/"><img src="https://img.shields.io/badge/Instagram-techiekrishnakayaking-E4405F?style=flat-square&logo=instagram&logoColor=white" /></a>&nbsp;
  <a href="https://play.google.com/store/apps/details?id=co.diaz.ycvkc&hl=en_IN"><img src="https://img.shields.io/badge/Play_Store-Download_App-414141?style=flat-square&logo=google-play&logoColor=white" /></a>
</p>
