# Research: sources/llvm-project/clang/test/utils/update_cc_test_checks/lit.local.cfg

Source group: `group-006097-8a6e216702aa`
Grouped report: `Docs/researches/groups/group-006097-8a6e216702aa_research.md`

## `sources/llvm-project/clang/test/utils/update_cc_test_checks/lit.local.cfg`
- Purpose: local `lit` config for `update_cc_test_checks` tests, overriding the parent suite behavior.
- Important symbols/configuration: disables the directory for standalone Clang builds; narrows suffixes to `.test`; builds substitutions `%update_cc_test_checks`, `%clang_tools_dir`, and `%lit`.
- Dependencies/integration: depends on LLVM’s `utils/update_cc_test_checks.py`, the just-built `clang`, `opt`, and `llvm-lit`; forces `--version=1` so expectations do not churn when defaults change.
- Risks/study notes: this file is test-harness glue; if tool paths or standalone-build semantics change, these tests silently become unsupported or misconfigured.
