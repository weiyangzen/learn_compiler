# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/combined-copy.c

Source group: `group-005070-771707a6b92c`
Grouped report: `Docs/researches/groups/group-005070-771707a6b92c_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/combined-copy.c`
- Purpose: large coverage test for combined compute constructs with `copy` clauses, including scalars, arrays, pointers, globals, struct members, array sections, async/device_type modifiers, and nested member/element addressing.
- Important symbols/configuration: `acc_compute`, `acc_compute_members`, `copy_member_of_array_element_member`, and `modifier_list` collectively exercise `parallel/serial/kernels loop copy(...)`. Key ops are `acc.copyin`, `acc.copyout`, `acc.bounds`, `cir.get_member`, `cir.get_element`, and `cir.get_global`.
- Dependencies: OpenACC combined construct lowering, CIR aggregate addressing for arrays/structs, ACC data-clause attributes/modifiers (`always`, `alwaysin`, `alwaysout`, `capture`), and async/device-type encoding into `acc.copyin/copyout` and enclosing constructs.
- Integration role: this is effectively the main matrix test for `copy` clause lowering in CIR, including cleanup ordering after combined regions and correct name rendering for complex designators like `outer.inner[2].b`.
- Risks: extremely brittle and expensive to maintain because it hard-codes operand order, cleanup order, and exact bounds construction; broad scope makes failures harder to localize; no negative/error-path checks.
- Study notes: `copy` lowers as `copyin` before region plus reversed-order `copyout` after region; `copyout` for array sections reuses the same computed `acc.bounds`; complex member expressions are materialized through chained `cir.get_member`/`cir.get_element`.
