# Research: sources/llvm-project/clang/test/CodeGen/X86/avx-cxx-record.cpp

Source group: `group-005723-544a18ed316a`
Grouped report: `Docs/researches/groups/group-005723-544a18ed316a_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx-cxx-record.cpp`
- Purpose: ABI test for returning C++ records composed from multiple vector-valued base subobjects.
- Configuration: compares current ABI against `-fclang-abi-compat=20` and PS4 target behavior; optimized IR is used to expose calling convention shape.
- Important symbols: `XMM1/XMM2` using 16-byte vector `UInt64x2`, `YMM1/YMM2` using 32-byte vector `UInt64x4`, plus functions `foo()` and `bar()` that populate each base subobject explicitly.
- Dependencies: GNU vector attributes `__vector_size__`, `may_alias`, Itanium-mangled functions `_Z3foov` and `_Z3barv`.
- Integration role: regression coverage for how non-trivial-looking but aggregate vector records are returned, including compatibility with older Clang ABI behavior.
- Risks/study notes: ABI-sensitive and target-sensitive; the visible distinction is indirect sret-style return in current mode versus direct vector return under compatibility modes.
