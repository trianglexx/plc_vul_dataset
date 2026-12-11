# PLCVul Dataset Description

The data file, `PLCVul-Processed-1553/PLCVul.jsonl`, contains **1,553 triplets**, each consisting of clean, vulnerable, and patched code. The file uses JSONL format, with one JSON record per line.

## Data Splits

A random seed of 42 is used, with a target training/validation/test ratio of 8:1:1. Samples in the same group and their code variants are kept in the same partition. 

| Counting unit | Training | Validation | Test |
| --- | ---: | ---: | ---: |
| Triplets | 1,241 | 156 | 156 |
| Binary classification instances (clean + vulnerable) | 2,482 | 312 | 312 |

## Main Fields

| Field | Description |
| --- | --- |
| `sample_id` | Unique triplet identifier |
| `clean_code`, `vul_code`, `patch_code` | Clean, vulnerable, and patched ST source code |
| `source_repo`, `source_hash`, `repo_group` | Source repository, source-code identifier, and grouping key |
| `vuln_type`, `cwe_ids`, `risk_family` | Vulnerability type, list of CWE identifiers, and risk category; unmapped risk categories are empty |
| `trigger_short`, `evidence_short`, `diff` | Trigger conditions, vulnerability evidence, and code-difference descriptions |
| `strict_all_ok`, `strict_checks` | Compilation-check flags and records for the three code variants |
