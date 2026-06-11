# Research: sources/llvm-project/clang/test/CodeGen/X86/rot-intrinsics.c

Source group: `group-005735-6c98b9652032`
Grouped report: `Docs/researches/groups/group-005735-6c98b9652032_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/rot-intrinsics.c`
- Purpose: codegen and constexpr coverage for x86 rotate intrinsics and MS-compatible `_rot*` wrappers across C/C++, Linux/MSVC triples, and 32-bit vs 64-bit `long`.
- Key symbols/config: `__rolb/__rolw/__rold/__rolq`, `__ror*`, `_rotwl/_rotl/_lrotl`, `_rotwr/_rotr/_lrotr`, `TEST_CONSTEXPR`, `CHECK-32BIT-LONG`, `CHECK-64BIT-LONG`, `__x86_64__`, `__LP64__`, `_MSC_VER`.
- Dependencies/integration: depends on `<x86intrin.h>` and `builtin_test_helpers.h`; verifies Clang lowers rotates to `llvm.fshl.*` / `llvm.fshr.*` with width-sensitive behavior matching target ABI.
- Risks/study notes: main risk is ABI-sensitive `unsigned long` width and MSVC-vs-LP64 behavior; this file also checks constant-evaluation support, including the experimental constant interpreter.
