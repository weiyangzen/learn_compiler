# Research: sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/policy/overloaded/nds_vd4dots.c

Source group: `group-005177-d6252bc780cd`
Grouped report: `Docs/researches/groups/group-005177-d6252bc780cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/policy/overloaded/nds_vd4dots.c`
Purpose: verifies overloaded Andes dot-product intrinsics `__riscv_nds_vd4dots_*` lower correctly for signed-signed inputs. It targets `+xandesvdot` on `riscv64`/`+zve64x` and covers two shape families: `i8 x i8 -> i32` and `i16 x i16 -> i64`, each across multiple LMULs and `_tu/_tum/_tumu/_mu` policy forms. Important symbols are the overloaded entry points (`__riscv_nds_vd4dots_tu`, etc.), the type-driven intrinsic selection, and the trailing policy immediate in checks (`2/0/1`). Dependencies are `<andes_vector.h>` overload resolution and LLVM intrinsics like `@llvm.riscv.nds.vd4dots[.mask].nxv4i32.nxv16i8.nxv16i8.i64`. Integration role: ensures overloaded C APIs preserve operand signedness and widening-accumulate destination width. Risks/study notes: overloaded tests are sensitive to silent signature collisions; the best study angle is how Clang derives the intrinsic variant purely from destination and operand vector element types.
