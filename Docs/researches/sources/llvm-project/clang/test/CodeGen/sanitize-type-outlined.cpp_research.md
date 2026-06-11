# Research: sources/llvm-project/clang/test/CodeGen/sanitize-type-outlined.cpp

Source group: `group-005774-3bb178e3e5ce`
Grouped report: `Docs/researches/groups/group-005774-3bb178e3e5ce_research.md`

## `sources/llvm-project/clang/test/CodeGen/sanitize-type-outlined.cpp`
Purpose: compares inline versus outlined TypeSanitizer instrumentation under `-f[no-]sanitize-type-outline-instrumentation`. Important symbol is `alias`, which performs suspicious type-punning through `int*` to `float*`; checks key off calls to `__tysan_instrument_mem_inst` and `__tysan_instrument_with_shadow_update` only in outlined mode. Dependencies are TypeSanitizer and the outline instrumentation flag; integration role is pass/codegen strategy selection, not semantic correctness of detection itself. Risk/study notes: outlined mode affects code size and call overhead, so ensuring the switch actually changes IR is the point.
