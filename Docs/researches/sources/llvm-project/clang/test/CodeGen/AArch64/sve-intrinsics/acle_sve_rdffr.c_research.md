# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_rdffr.c

Source group: `group-005139-2bd86e1c3b78`
Grouped report: `Docs/researches/groups/group-005139-2bd86e1c3b78_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_rdffr.c`
- Purpose: Minimal CodeGen coverage for `svrdffr()` and `svrdffr_z(pg)`, both returning `svbool_t`.
- Important symbols/configuration: Simpler than the surrounding files: no overloaded-form macro, no SME streaming attribute, and `opt` includes `instcombine` in addition to `mem2reg` and `tailcallelim`.
- Dependencies/integration role: Confirms both entry points lower to `llvm.aarch64.sve.rdffr.z`; the plain form is checked as a call with an all-true predicate (`splat (i1 true)`), while the `_z` form forwards the user-supplied predicate.
- Risks/study notes: Coverage is intentionally narrow and only validates IR shape for the two API entry points. It is a good reference for how default-predicate wrappers are expected to canonicalize before FileCheck.
