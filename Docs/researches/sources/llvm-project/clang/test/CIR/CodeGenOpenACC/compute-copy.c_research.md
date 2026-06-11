# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-copy.c

Source group: `group-005075-d5c2d4e5510d`
Grouped report: `Docs/researches/groups/group-005075-d5c2d4e5510d_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-copy.c`
- Purpose: exhaustive CIR codegen regression test for OpenACC `copy` on C scalars, globals, pointers, arrays, multidimensional arrays, pointer arrays, struct members, async clauses, device-type-specific async clauses, and data-slice syntax.
- Important configuration: single `RUN` line uses `%clang_cc1 -fopenacc -emit-cir -fclangir` and validates exact CIR/ACC op sequences with `FileCheck`; warning suppression indicates intentional coverage of ambiguous/self-conflicting async forms.
- Important symbols: `acc_compute`, `acc_compute_members`, `modifier_list`, global `int global`, local storage checked via `cir.alloca`, member access via `cir.get_member`, globals via `cir.get_global`, slices via `acc.bounds`, and data movement ops `acc.copyin`/`acc.copyout`.
- Dependencies and integration role: depends on Clang OpenACC parsing plus CIR lowering to ACC dialect ops (`acc.parallel`, `acc.serial`, `acc.kernels`, `acc.yield`, `acc.terminator`), CIR integer/float constants, and conversion casts for async/bounds operands. It is an end-to-end frontend regression test, not a unit test.
- Coverage highlights: verifies reverse-order copyout emission, duplicate operands when a variable appears in multiple `copy` clauses, modifier canonicalization (`always`, `alwaysin`, `alwaysout`, `capture`), async forms with plain/default/device-specific queues, and slice lowering for `a[i]`, `a[i:n]`, `a[:n]`, `a[i:]`, multi-rank slices, and member expressions.
- Risks: highly brittle by design because it locks exact op ordering, names, and some canonical modifier/device ordering; benign implementation refactors in CIR or ACC lowering can break it without semantic regressions.
- Study notes: this file is the main map of how C OpenACC `copy` should lower in CIR. The repeated patterns show the ownership model clearly: `copy` becomes `copyin` before region plus `copyout` after region, while slices are represented by explicit `acc.bounds` objects passed to both directions.
