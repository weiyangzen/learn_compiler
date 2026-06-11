# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_aba.c

Source group: `group-005146-4ecf596bdee1`
Grouped report: `Docs/researches/groups/group-005146-4ecf596bdee1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_aba.c`
- Purpose: Verifies ACLE `svaba*` absolute-difference-and-accumulate intrinsics for signed/unsigned element widths and scalar `_n_` forms.
- Important symbols/config: Shared `SVE_ACLE_FUNC` macro supports both canonical and `SVE_OVERLOADED_FORMS`; run lines test C and C++, latest ABI compatibility, `+sve +sve2`, and `-O1`. `_n_` variants check scalar splat via `insertelement` + `shufflevector`.
- Dependencies/integration/risks/study notes: Depends entirely on `<arm_sve.h>` mapping to `llvm.aarch64.sve.saba/uaba.*`. Integration role is intrinsic-name/overload resolution coverage. Risk is brittleness to intrinsic renaming or frontend scalar-lane broadcast strategy changes.
