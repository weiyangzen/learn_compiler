# Research: sources/linux/arch/csky/mm/Makefile

## Purpose
This build description controls how `sources/linux/arch/csky/mm/Makefile` participates in the kernel build. It selects objects or exported header lists through directives such as `obj-y`, `obj-y`, `obj-y`, `obj-y`, and `obj-$(CONFIG_HIGHMEM`.

## Important APIs/Data Structures
Build-facing variables/macros: `obj-y`, `obj-$(CONFIG_HIGHMEM`, and `obj-$(CONFIG_HAVE_TCM`.

## Control Flow
The build flow is declarative. Kbuild reads directives such as `obj-y`, `obj-$(CONFIG_HIGHMEM`, and `obj-$(CONFIG_HAVE_TCM`, decides which objects are compiled, and applies any per-object flag overrides before linking the architecture subtree.

## Dependencies
Conditional behavior is gated by `CONFIG_CPU_HAS_CACHEV2`, `CONFIG_HAVE_TCM`, and `CONFIG_HIGHMEM`. Build integration depends on Kbuild variables `obj-y`, `obj-$(CONFIG_HIGHMEM`, and `obj-$(CONFIG_HAVE_TCM`.

## Integration Points
The file integrates with the kernel build by deciding how objects in `sources/linux/arch/csky/mm` are compiled and linked. Any change here alters which source files appear in the final image and which compiler flags apply.

## Risks
Incorrect object selection or per-object flags can produce missing symbols, duplicate objects, tracing recursion, or hard-to-diagnose link failures.

## Test/Build Signals
The main signal is whether Kbuild selects the expected objects and completes compile/link without missing-symbol or flag-conflict errors. Important coverage should include configurations gated by `CONFIG_CPU_HAS_CACHEV2`, `CONFIG_HAVE_TCM`, and `CONFIG_HIGHMEM`. Relevant build hooks include `obj-y`, `obj-$(CONFIG_HIGHMEM`, and `obj-$(CONFIG_HAVE_TCM`.
