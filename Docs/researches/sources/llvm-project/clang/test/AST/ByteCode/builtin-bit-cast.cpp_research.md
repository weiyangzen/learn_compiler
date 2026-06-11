# Research: sources/llvm-project/clang/test/AST/ByteCode/builtin-bit-cast.cpp

Source group: `group-005011-5e3a9dc05bfb`
Grouped report: `Docs/researches/groups/group-005011-5e3a9dc05bfb_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/builtin-bit-cast.cpp`
- Purpose: exhaustive constexpr coverage for `__builtin_bit_cast`, mostly comparing legacy vs new constant interpreter diagnostics across endianness and ABI-sensitive targets.
- Important symbols/configuration: `LITTLE_END`, helper templates `bit_cast`, `check_round_trip`, `round_trip`; many namespaces isolate cases like pointer/nullptr casts, unions, references, vectors, complexes, `_BitInt`, bit-fields, inheritance layouts, and discarded results. `// both-error`, `ref-error`, `expected-error` encode intended divergence.
- Dependencies/integration: driven by `%clang_cc1 -verify` with `-std=c++2a`, optional `-fexperimental-new-constant-interpreter`, big-endian AArch64 and PPC IEEE long double variants. Depends on Clang builtin semantics for layout, trivial-copyability, pointer/reference restrictions, and constant-expression lifetime rules.
- Risks/study notes: highly target-layout dependent; many assertions intentionally pin byte order, padding, vector packing, and `_BitInt` support. Good map of unsupported/partially supported interpreter areas: bit-fields, unions, pointers/member pointers, reference members, non-trivial classes, and non-byte-multiple `bool` vectors.
