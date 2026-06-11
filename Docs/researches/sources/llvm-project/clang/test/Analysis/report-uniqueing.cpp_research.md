# Research: sources/llvm-project/clang/test/Analysis/report-uniqueing.cpp

Source group: `group-005045-4f4465489b93`
Grouped report: `Docs/researches/groups/group-005045-4f4465489b93_research.md`

## `sources/llvm-project/clang/test/Analysis/report-uniqueing.cpp`
Purpose: regression for diagnostic deduplication across template instantiations and declarations that share a source location. The same obsolete `bzero` warning should surface once even though `foo` is instantiated with different pointer types.

Important symbols/configuration: templated `foo(T l)` emits the deprecated-call warning at a single source line; `p(int*, unsigned*)` forces two instantiations. `-analyzer-checker=security` is enough because the test is about report uniquing, not flow.

Dependencies/integration role: depends on security checker report generation and the frontend diagnostic/reporting pipeline. It is likely consumed by scan-build/reporting stability work.

Risks/study notes: failures show up as duplicate diagnostics, not wrong analysis. Useful when changing report identity keys or template-instantiation source mapping.
