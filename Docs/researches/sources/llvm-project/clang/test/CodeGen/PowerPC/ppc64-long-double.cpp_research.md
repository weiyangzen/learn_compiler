# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-long-double.cpp

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-long-double.cpp`
Purpose: Validates PowerPC64 long-double mode selection in C++: storage type, mangling, and predefined macros.

Important symbols/configuration: Runs cover musl default FP64, GNU + `-mlong-double-64`, IEEE quad via `-mabi=ieeelongdouble`, and IBM quad default. Checks examine global type of `x`, `sizeof(x)`, mangled name of `foo`, and macro definitions like `__LONG_DOUBLE_IEEE128__`.

Dependencies: C++ mangling, target ABI mode flags, preprocessor macro emission.

Integration role: Ensures language-visible long-double mode changes are consistent across IR and front-end defines.

Risks: Mangled names differ by type identity, so any type-model change breaks ABI. musl’s default requires special coverage because it differs from GNU.

Study notes: This file is a compact map of the three distinct long-double modes on PPC64: 64-bit double, IEEE fp128, and IBM `ppc_fp128`.
