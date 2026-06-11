# Research: sources/llvm-project/clang/test/CodeGenCXX/builtin-launder.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/builtin-launder.cpp`
- Purpose: verifies when `__builtin_launder` is a plain identity and when it lowers to `llvm.launder.invariant.group`.
- Key pieces: positive cases with polymorphic / virtual-base / virtual-member-containing types, negative cases with plain structs, references, recursion, arrays, and template wrappers like `WithMember` / `WithBase`.
- Integration / risks / study notes: dual RUN lines distinguish strict-vtable mode from non-strict mode; important study point is that Clang only launders when LLVM actually models useful invariants, leaving several standard-theoretic cases intentionally as no-ops.
