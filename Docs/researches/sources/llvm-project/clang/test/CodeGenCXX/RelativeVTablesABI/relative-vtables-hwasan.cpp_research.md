# Research: sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/relative-vtables-hwasan.cpp

Source group: `group-005778-9ea2b12e2ae0`
Grouped report: `Docs/researches/groups/group-005778-9ea2b12e2ae0_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/relative-vtables-hwasan.cpp`
Purpose: checks that hidden backing vtables and RTTI proxies are marked `no_sanitize_hwaddress` under HWASan. This matters because the relative layout self-references the hidden local table, and instrumentation would corrupt those raw relative relationships. Integration spans IRGen plus sanitizer attribute propagation; risk is sanitizer rewriting of ABI-critical constants.
