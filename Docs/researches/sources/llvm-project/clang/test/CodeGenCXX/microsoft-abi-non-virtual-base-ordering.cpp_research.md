# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-non-virtual-base-ordering.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-non-virtual-base-ordering.cpp`
A layout-only check that under the MS ABI, non-virtual bases with vfptrs (`C1`, `C2`) are laid out before a non-polymorphic base (`C0`) in `C3`. It is a compact record-layout regression test; study note: this ordering matters for ABI compatibility and downstream pointer-adjustment math.
