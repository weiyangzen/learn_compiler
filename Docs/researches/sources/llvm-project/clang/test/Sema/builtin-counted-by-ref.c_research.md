# Research: sources/llvm-project/clang/test/Sema/builtin-counted-by-ref.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/builtin-counted-by-ref.c`
Purpose: extensive semantic test for `__builtin_counted_by_ref` with `counted_by` flexible-array and pointer members. Important coverage includes legal dereference/`sizeof`/`_Alignof` use, strict arity, direct-member-access requirement, side-effect bans, prohibition on assigning/passing/returning the pseudo-reference value, illegal arithmetic/subscript on it, fallback `void *` behavior for unannotated members, and return-type specialization based on counter field type. Integration role: defines a very constrained front-end-only API for safe counted-by metadata access; study note: expression-form restrictions are the main feature here.
