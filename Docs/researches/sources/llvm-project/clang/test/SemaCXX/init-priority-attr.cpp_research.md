# Research: sources/llvm-project/clang/test/SemaCXX/init-priority-attr.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/init-priority-attr.cpp`
Purpose: validates `init_priority` attribute parsing, argument checking, applicability restrictions, reserved-priority diagnostics, and unknown-attribute fallback on unsupported targets. Symbols/config: class `Two`, variables `foo`, `loo`, `goo`, `coo`, `zoo`, `boo`, `koo`, `auto_var`, `struct_var`, macros `SYSTEM` and `NOERROR`. Dependencies/integration: attribute semantics plus warning/error policy across different triples and system-header suppression. Risks/study: this is as much about target support and warning severity as it is about attribute syntax.
