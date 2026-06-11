# Research: sources/llvm-project/clang/test/Analysis/check-analyzer-fixit.py

Source group: `group-005037-9ce4c615527d`
Grouped report: `Docs/researches/groups/group-005037-9ce4c615527d_research.md`

## `sources/llvm-project/clang/test/Analysis/check-analyzer-fixit.py`
Purpose: Python harness that runs `clang -cc1 -analyze` with `apply-fixits=true`, diffs the rewritten test, and validates `CHECK-FIXES` expectations. Key functions are `write_file`, `run_test_once`, and `main`; dependencies are `argparse`, `os`, `re`, `subprocess`, and external tools `clang`, `diff`, and `FileCheck`. Integration role: reusable lit helper for analyzer fix-it tests, including stripping `CHECK-*` payloads while preserving line numbers. Risks/study notes: file extension normalization defaults unknown sources to `.cpp`, and failure paths print analyzer/FileCheck output before re-raising.
