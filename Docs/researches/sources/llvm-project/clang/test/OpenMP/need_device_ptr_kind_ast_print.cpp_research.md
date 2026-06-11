# Research: sources/llvm-project/clang/test/OpenMP/need_device_ptr_kind_ast_print.cpp

Source group: `group-005882-187eb2fa08b6`
Grouped report: `Docs/researches/groups/group-005882-187eb2fa08b6_research.md`

## `sources/llvm-project/clang/test/OpenMP/need_device_ptr_kind_ast_print.cpp`
- Purpose: AST-print smoke test for OpenMP 6.1 `declare variant adjust_args(need_device_ptr(...))` syntax.
- Important symbols/config: `device_impl` is the variant target; `host_entry_a` uses `fb_nullify`, `host_entry_b` uses `fb_preserve`. Main simply calls both entry points; no diagnostics expected.
- Dependencies/integration/risk: depends on parser/printer support for the new `need_device_ptr` kind tokens. Minimal visible checks, so its main role is acceptance/regression rather than detailed semantic verification.
