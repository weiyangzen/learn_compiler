# Research: sources/llvm-project/clang/test/CodeGen/attr-counted-by.c

Source group: `group-005752-f818df424cae`
Grouped report: `Docs/researches/groups/group-005752-f818df424cae_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-counted-by.c`
- Purpose: Comprehensive CodeGen and sanitizer test matrix for `counted_by` on flexible arrays, `__builtin_dynamic_object_size`, interior pointers, casts, unions, globals, compound literals, nested indirection, and negative/invalid cases.
- Important symbols/configuration: `COUNTED_BY` toggles the attribute macro; `__bdos(P)` wraps `__builtin_dynamic_object_size(P, 0)`; key layouts are `annotated`, `union_of_fams`, `anon_struct`, `tests_foo`, `annotated_with_array`, and other targeted reproducer structs. Runs combine `-fstrict-flex-arrays=3` with and without UBSan/object-size sanitizers.
- Dependencies: Heavy reliance on `%clang_cc1`, `FileCheck`, UBSan entry points (`__ubsan_handle_out_of_bounds_abort`, `__ubsan_handle_type_mismatch_v1_abort`), LLVM intrinsics (`llvm.smax.*`, `llvm.memcpy`, lifetime intrinsics), and explicit TBAA metadata checks.
- Integration role: Early tests validate the core contract: annotated flexible arrays produce bounds checks and computable dynamic sizes, while unannotated builds often return `-1`. Later tests stress propagation through casts, nested struct/union members, multidimensional indexing, pointer chains, generic expressions, and invalid forms that should deliberately fall back or trap.
- Risks: This is a broad regression surface. Small changes in Sema canonicalization, CFG simplification, sanitizer insertion order, or dynamic-size modeling can break dozens of expected IR details. The file also documents intentionally unsupported cases such as pointer arithmetic with side effects, arrays of flexible-array structs, and unsafe reinterpretations.
- Study notes: The most useful reading strategy is by theme: `test1`-`test11` cover direct FAM access and `bdos`; `test12`-`test19` cover globals/compound literals/reproducer bugs; `test20`-`test35` focus on unsupported transformations, nested pointers, and structural edge cases; `test36`-`test40` cover global state, comma expressions, negative counts, and forward-declaration robustness.
