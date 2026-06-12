# Research: sources/linux/arch/x86/coco/sev/Makefile

## Purpose
Defines the AMD SEV-specific CoCo object list and strips problematic sanitizers or coverage from the `noinstr` helper object.

## Important APIs/Data Structures
- `obj-y += core.o noinstr.o vc-handle.o svsm.o` selects the SEV-specific runtime components.
- UBSAN, KASAN, KCSAN, and GCOV are disabled for `noinstr.o` because inline instrumentation would violate its constraints.

## Control Flow
There is no runtime behavior. The makefile simply tells kbuild which SEV objects to compile and ensures the `noinstr` helper stays free of sanitizer and coverage instrumentation even when the wider build enables them.

## Dependencies
Depends on the kernel build system and the referenced SEV source files in the `coco/sev` subtree.

## Integration Points
This file is the vendor-specific runtime build entry for AMD SEV support under the generic CoCo tree.

## Risks
If `noinstr.o` ever regains instrumentation through build-system drift, low-level exception or GHCB paths could become unsafe. The object list also defines which SEV capabilities make it into the final kernel at all.

## Test/Build Signals
Build signal is the expected SEV object set with sanitizers suppressed where requested. Runtime signal is indirect through low-level SEV runtime helpers remaining safe to execute in `noinstr` contexts.
