# Research: sources/llvm-project/clang/test/CodeGenCXX/ibm128-declarations.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ibm128-declarations.cpp`
- Purpose: verifies Clang’s representation of `__ibm128` in globals, members, arithmetic, varargs, templates, typedef modes, constructors, and debug info.
- Important symbols/config: globals `sgf`, `arrgf`, `gf`, `ci`; class `CTest`; arithmetic function `func_arith`; variadic `func_vaarg`; template specializations `T1<__ibm128>`, `T2<Q>`; GCC mode typedefs `w128ibm`, `w128ibm_c`.
- Dependencies/integration: PowerPC64/PowerPC64LE, C++20, debug info enabled; checks `ppc_fp128` IR type and `DW_ATE_float` metadata.
- Risks/study notes: wide coverage of one extended FP type; especially useful for studying vararg access and debug type emission for nonstandard FP formats.
