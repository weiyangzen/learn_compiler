# Research: sources/llvm-project/clang/test/CIR/CodeGen/trivial-abi.cpp

Source group: `group-005062-2f21c1e18d50`
Grouped report: `Docs/researches/groups/group-005062-2f21c1e18d50_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/trivial-abi.cpp`
Purpose: large ABI regression suite for `[[trivial_abi]]` and related return/parameter passing behavior, adapted from Clang’s C++ tests. Important symbols are `Small`, `Large`, `Trivial`, `NonTrivial`, the `B0`/`B1`/`D0` thunk case, many `testParam*`/`testReturn*`/`testCall*` helpers, exception-call cases, and packed `GH93040::S`; CIR mostly checks constructor/call/destructor sequencing, while LLVM/OGCG reflect ABI convention differences like register returns vs sret/byval. Dependencies: C++11, `x86_64`, and three-way CIR/LLVM/OGCG comparison. Integration role: it protects ABI-lowering decisions around “trivial for calls” semantics, which are critical for interop with non-CIR codegen. Risk/study note: this file is inherently target-specific and convention-heavy; OGCG differences are intentional in places and should be read as ABI baselines, not always as exact CIR goals.
