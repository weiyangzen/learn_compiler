# Research: sources/linux/arch/csky/kernel/vdso/Makefile

## Purpose
This build description controls how `sources/linux/arch/csky/kernel/vdso/Makefile` participates in the kernel build. It selects objects or exported header lists through directives such as `obj-vdso`, `targets`, `obj-vdso`, `obj-vdso`, and `obj-vdso`.

## Important APIs/Data Structures
Build-facing variables/macros: `obj-vdso`, `targets`, and `obj-y`.

## Control Flow
The build flow is declarative. Kbuild reads directives such as `obj-vdso`, `targets`, and `obj-y`, decides which objects are compiled, and applies any per-object flag overrides before linking the architecture subtree.

## Dependencies
Build integration depends on Kbuild variables `obj-vdso`, `targets`, and `obj-y`.

## Integration Points
The file integrates with the kernel build by deciding how objects in `sources/linux/arch/csky/kernel/vdso` are compiled and linked. Any change here alters which source files appear in the final image and which compiler flags apply.

## Risks
Incorrect object selection or per-object flags can produce missing symbols, duplicate objects, tracing recursion, or hard-to-diagnose link failures.

## Test/Build Signals
The main signal is whether Kbuild selects the expected objects and completes compile/link without missing-symbol or flag-conflict errors. Relevant build hooks include `obj-vdso`, `targets`, and `obj-y`.
