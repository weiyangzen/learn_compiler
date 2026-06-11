# Research: sources/llvm-project/clang/test/Sema/warn-lifetime-safety-dataflow.cpp

Source group: `group-006059-37736eecc786`
Grouped report: `Docs/researches/groups/group-006059-37736eecc786_research.md`

## `sources/llvm-project/clang/test/Sema/warn-lifetime-safety-dataflow.cpp`
- Purpose: FileCheck-based introspection test for the internal lifetime dataflow engine, verifying emitted facts such as origins, uses, merges, expirations, and escapes.
- Important symbols/config: run with `-mllvm -debug-only=LifetimeFacts`; functions like `return_local_addr`, `loan_expires_cpp`, `overwrite_origin`, `pointer_indirection`, `test_use_lifetimebound_call`, and `test_reference_variable` contain embedded `CHECK` patterns.
- Dependencies/integration: depends on Clang assertions build and exact debug output schema; this is lower-level than ordinary `-verify` tests.
- Risks/study notes: fragile by design because it validates internal representation details; comments identify current limitations such as poor `nullptr` representation and missing propagation across unary `*`.
