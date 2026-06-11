# Research: sources/llvm-project/clang/test/CIR/CodeGen/builtin-call.cpp

Source group: `group-005054-bb1583b58bec`
Grouped report: `Docs/researches/groups/group-005054-bb1583b58bec_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/builtin-call.cpp`
- Purpose: tests builtin-related global initialization and inline builtin wrapper calls in C++.
- Important symbols/config: global `parsed = strtod(str, nullptr)` and `v = memcpy(nullptr, nullptr, 1)`; checks both pre-lowering CIR ctor form and lowered `__cxx_global_var_init*` functions.
- Dependencies/integration: exercises global-init lowering, builtin/external function references, null pointer constants, and CIR call emission inside synthesized init functions. `memcpy.inline` demonstrates inline wrapper preservation around `__builtin_memcpy`.
- Risks/study notes: notable for showing two stages of CIR: before lowering-prep and after. Good reference for how constant-looking globals that need runtime calls are split into zero-initialized storage plus init functions.
