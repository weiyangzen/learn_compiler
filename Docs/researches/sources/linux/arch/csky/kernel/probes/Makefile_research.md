# Research: sources/linux/arch/csky/kernel/probes/Makefile

## Purpose
This build description controls how `sources/linux/arch/csky/kernel/probes/Makefile` participates in the kernel build. It selects objects or exported header lists through directives such as `obj-$(CONFIG_KPROBES`, `obj-$(CONFIG_KPROBES`, `obj-$(CONFIG_KPROBES_ON_FTRACE`, and `obj-$(CONFIG_UPROBES`.

## Important APIs/Data Structures
Build-facing variables/macros: `obj-$(CONFIG_KPROBES`, `obj-$(CONFIG_KPROBES_ON_FTRACE`, and `obj-$(CONFIG_UPROBES`.

## Control Flow
The build flow is declarative. Kbuild reads directives such as `obj-$(CONFIG_KPROBES`, `obj-$(CONFIG_KPROBES_ON_FTRACE`, and `obj-$(CONFIG_UPROBES`, decides which objects are compiled, and applies any per-object flag overrides before linking the architecture subtree.

## Dependencies
Conditional behavior is gated by `CONFIG_KPROBES`, `CONFIG_KPROBES_ON_FTRACE`, and `CONFIG_UPROBES`. Build integration depends on Kbuild variables `obj-$(CONFIG_KPROBES`, `obj-$(CONFIG_KPROBES_ON_FTRACE`, and `obj-$(CONFIG_UPROBES`.

## Integration Points
The file integrates with the kernel build by deciding how objects in `sources/linux/arch/csky/kernel/probes` are compiled and linked. Any change here alters which source files appear in the final image and which compiler flags apply.

## Risks
Incorrect object selection or per-object flags can produce missing symbols, duplicate objects, tracing recursion, or hard-to-diagnose link failures.

## Test/Build Signals
The main signal is whether Kbuild selects the expected objects and completes compile/link without missing-symbol or flag-conflict errors. Important coverage should include configurations gated by `CONFIG_KPROBES`, `CONFIG_KPROBES_ON_FTRACE`, and `CONFIG_UPROBES`. Relevant build hooks include `obj-$(CONFIG_KPROBES`, `obj-$(CONFIG_KPROBES_ON_FTRACE`, and `obj-$(CONFIG_UPROBES`.
