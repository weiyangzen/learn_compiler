# Research: sources/llvm-project/clang/test/CodeGen/annotations-field.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/annotations-field.c`
Purpose: verifies field-level `annotate` attributes turn into `llvm.ptr.annotation` calls when accessing/storing through struct members, including AMDGPU constant/global address-space differences. Important symbols/config: `struct foo { int v ... }`, global `gf`, two annotations `v_ann_0/v_ann_1`, and target prefixes `X86/AMDGPU`; integration is member-access instrumentation and metadata-string placement. Risks/study notes: global-field access on non-default address-space targets requires the correct addrspacecast and metadata pointer address space.
