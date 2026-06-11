# Research: sources/llvm-project/clang/test/Sema/aarch64-vpcs.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-vpcs.c`
Attribute-semantics twin of `aarch64-svepcs.c` for `aarch64_vector_pcs`. It validates misuse on non-functions, no-argument form, incompatibility with `preserve_all`, redeclaration conflicts, and function-pointer type mismatch. Study note: compare this with the SVE PCS file to see the shared attribute validation path with different CC identifiers.
