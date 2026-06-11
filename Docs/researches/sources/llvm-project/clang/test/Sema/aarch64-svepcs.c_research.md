# Research: sources/llvm-project/clang/test/Sema/aarch64-svepcs.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-svepcs.c`
Attribute-semantics test for `aarch64_sve_pcs`. It checks invalid application to non-function types, rejected arguments, incompatibility with `preserve_all`, redeclaration mismatches against `cdecl` or default CC, and function-pointer incompatibility via `aasvepcs_fn_ty`. Integration is with Clang’s AArch64 calling-convention attribute handling; study note: function type compatibility, not just declarations, is the key behavior under test.
