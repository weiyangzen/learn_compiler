# Research: sources/llvm-project/clang/test/SemaOpenCL/lit.local.cfg

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaOpenCL/lit.local.cfg`
Purpose: local lit configuration override for this test directory. Important config: inserts a substitution making `%clang` fail with a message, forcing tests to use `%clang_cc1` directly. Dependencies: lit’s Python config object. Integration role: prevents accidental driver-based Sema tests, which would change diagnostics and pipeline behavior. Risks: any test copied here that genuinely needs the driver will fail until it opts out or uses a different directory. Study notes: this is test-infra hardening, not compiler logic.
