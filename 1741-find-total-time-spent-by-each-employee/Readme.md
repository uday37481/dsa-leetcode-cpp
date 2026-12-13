# [1741. Find Total Time Spent by Each Employee](https://leetcode.com/problems/find-total-time-spent-by-each-employee/)

<img src="https://img.shields.io/badge/Difficulty-Easy-brightgreen" alt="Difficulty: Easy" />

---

<p>Table: <code>Employees</code></p>

<p>The table contains information about employees' office entry and exit records.</p>

<table>
  <thead>
    <tr>
      <th>Column Name</th>
      <th>Type</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>emp_id</td><td>int</td></tr>
    <tr><td>event_day</td><td>date</td></tr>
    <tr><td>in_time</td><td>int</td></tr>
    <tr><td>out_time</td><td>int</td></tr>
  </tbody>
</table>

<p><strong>Primary Key:</strong> (emp_id, event_day, in_time)</p>

<p>Each row represents an employee's entry and exit from the office on a particular day.</p>

<p>Employees can enter and leave the office multiple times on the same day. The time spent in the office for a single entry is calculated as <code>out_time - in_time</code>.</p>

<p>&nbsp;</p>

<p><strong>Task:</strong></p>

<p>Write a solution to calculate the total time <strong>in minutes</strong> spent by each employee on each day at the office.</p>

<p>The result should contain the following columns:</p>

<ul>
  <li><code>day</code> – The date of the office visit.</li>
  <li><code>emp_id</code> – The employee's ID.</li>
  <li><code>total_time</code> – The total time spent by the employee in the office on that day.</li>
</ul>

<p>Return the result table in <strong>any order</strong>.</p>

<p>&nbsp;</p>

<p><strong class="example">Example 1:</strong></p>

<pre>
<strong>Input:</strong>
Employees table:
+--------+------------+---------+----------+
| emp_id | event_day  | in_time | out_time |
+--------+------------+---------+----------+
| 1      | 2020-11-28 | 4       | 32       |
| 1      | 2020-11-28 | 55      | 200      |
| 1      | 2020-12-03 | 1       | 42       |
| 2      | 2020-11-28 | 3       | 33      |
| 2      | 2020-12-09 | 47      | 74      |
+--------+------------+---------+----------+

<strong>Output:</strong>
+------------+--------+------------+
| day        | emp_id | total_time |
+------------+--------+------------+
| 2020-11-28 | 1      | 173        |
| 2020-11-28 | 2      | 30         |
| 2020-12-03 | 1      | 41         |
| 2020-12-09 | 2      | 27         |
+------------+--------+------------+

<strong>Explanation:</strong>
Employee 1:
- On 2020-11-28: (32 - 4) + (200 - 55) = 173 minutes.
- On 2020-12-03: (42 - 1) = 41 minutes.

Employee 2:
- On 2020-11-28: (33 - 3) = 30 minutes.
- On 2020-12-09: (74 - 47) = 27 minutes.

The total time is calculated by adding the duration of all
office visits for each employee on each day.
</pre>

<p>&nbsp;</p>

<p><strong>Constraints:</strong></p>

<ul>
  <li>The primary key is <code>(emp_id, event_day, in_time)</code>.</li>
  <li><code>in_time</code> and <code>out_time</code> are between 1 and 1440.</li>
  <li><code>in_time</code> is always less than <code>out_time</code>.</li>
  <li>No two events on the same day intersect in time.</li>
  <li>An employee can have multiple office visits on the same day.</li>
</ul>

<p>&nbsp;</p>

<p><strong>Follow-up:</strong></p>

<p>How would you calculate the total time efficiently when an employee enters and leaves the office multiple times on the same day?</p>
