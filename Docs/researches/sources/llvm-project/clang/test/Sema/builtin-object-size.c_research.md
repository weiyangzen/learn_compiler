# Research: sources/llvm-project/clang/test/Sema/builtin-object-size.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/builtin-object-size.c`
Purpose: tests `__builtin_object_size` / `__builtin_dynamic_object_size` argument validation and downstream checked-builtin diagnostics. Important coverage includes mode range checks, overflow warnings for checked libc builtins, incomplete-type-containing flexible arrays (`pr28314`), statement-expression/address-of-array corner cases (`pr31843`), and flexible-array member sizing in `rd36094951_*`. Integration role: ties object-size reasoning to fortified builtin diagnostics; study note: the `DYNAMIC` macro flips the tested builtin but the semantic expectations are mostly shared.
