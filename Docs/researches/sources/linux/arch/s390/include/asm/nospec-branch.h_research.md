# Research: sources/linux/arch/s390/include/asm/nospec-branch.h

## Purpose
Declares the runtime policy and thunk entry points used to mitigate branch-speculation issues on s390 through expoline-style indirect branch trampolines.

## Important APIs/data structures
Key items are `nospec_disable`, `nobp`, `nobp_enabled()`, `nospec_init_branches()`, `nospec_auto_detect()`, `nospec_revert()`, `nospec_uses_trampoline()`, and the family of `__s390_indirect_jump_rN()` thunk symbols.

## Control flow
Runtime policy decides whether speculation thunks are in use based on build mode and `nospec_disable`. `nobp_enabled()` further checks facility 82 before enabling no-branch-prediction behavior. Indirect jumps can then be routed through per-register trampoline entry points.

## Dependencies
Depends on facility detection and on build-time `CC_USING_EXPOLINE`. The actual thunk assembly definitions live in `asm/nospec-insn.h`.

## Integration points
Used by speculation-mitigation setup code, alternative patching/revert flows, and any assembly/C sites that indirect through the exported thunks.

## Risks
Mitigation policy spans build-time, runtime, and hardware-facility state. If these knobs diverge, the kernel can think it is protected while running direct branches, or vice versa pay unnecessary overhead.

## Test/build signals
Signals include successful expoline builds, boot-time mitigation reporting, and correct branch-thunk usage under configured speculation controls. Security validation is more important than pure functional testing here.
