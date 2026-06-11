# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_get4.c

Source group: `group-005129-b4a01260b88d`
Grouped report: `Docs/researches/groups/group-005129-b4a01260b88d_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_get4.c`
- Purpose: Verifies `svget4_*` tuple extraction for 4-way tuples, including all major scalar element types plus `mf8`/`bf16`.
- Important symbols/config: Same overloaded macro and SME attribute pattern; explicit comment notes that Clang expands struct tuple parameters into one parameter per member.
- Dependencies: `<arm_sve.h>` and aggregate IR ops only.
- Integration role: Tests frontend ABI handling for the widest tuple family in this subset and confirms constant-index element access from coerced arguments.
- Risks: Highest ABI sensitivity among the tuple tests because of 4-member coercion; any tuple calling-convention change will invalidate the exact checks.
- Study notes: The comment about struct-to-parameter expansion is the key takeaway for understanding these `svgetN` tests.
