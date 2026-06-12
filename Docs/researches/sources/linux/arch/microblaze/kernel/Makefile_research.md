# Research: sources/linux/arch/microblaze/kernel/Makefile

## Purpose
This make fragment controls how `sources/linux/arch/microblaze/kernel/Makefile` contributes objects or build artifacts to its architecture subtree. It is a build-selection file rather than a runtime implementation.

## Important APIs/Data Structures
Build-facing directives: always-$(KBUILD_BUILTIN) := vmlinux.lds, obj-y += head.o dma.o exceptions.o \, obj-y += cpu/, obj-$(CONFIG_MODULES)		+= microblaze_ksyms.o module.o, obj-y				+= misc.o, obj-$(CONFIG_STACKTRACE)	+= stacktrace.o, obj-$(CONFIG_FUNCTION_TRACER)	+= ftrace.o mcount.o, obj-$(CONFIG_KGDB)		+= kgdb.o, obj-y	+= entry.o. These lines are the effective API because they decide which objects, generated files, or subdirectories become visible to Kbuild.

## Control Flow
Kbuild evaluates the assignments in declaration order: always-$(KBUILD_BUILTIN) := vmlinux.lds, obj-y += head.o dma.o exceptions.o \, obj-y += cpu/, obj-$(CONFIG_MODULES)		+= microblaze_ksyms.o module.o, obj-y				+= misc.o, obj-$(CONFIG_STACKTRACE)	+= stacktrace.o, obj-$(CONFIG_FUNCTION_TRACER)	+= ftrace.o mcount.o, obj-$(CONFIG_KGDB)		+= kgdb.o, obj-y	+= entry.o. Runtime behavior is indirect and depends on the objects selected here being compiled into later link steps.

## Dependencies
Dependencies are primarily Kbuild-level: the objects or generated files named here must exist and satisfy the selected configuration symbols.

## Integration Points
Integration occurs by object selection: every listed object or subdirectory becomes part of the architecture image only if this file’s assignments remain aligned with configuration state.

## Risks
Build-rule drift is the main risk: adding or renaming objects elsewhere without updating this file can silently exclude required code or generated headers from the final image.

## Test/Build Signals
Build inclusion is explicit through always-$(KBUILD_BUILTIN) := vmlinux.lds, obj-y += head.o dma.o exceptions.o \, obj-y += cpu/, obj-$(CONFIG_MODULES)		+= microblaze_ksyms.o module.o, obj-y				+= misc.o, obj-$(CONFIG_STACKTRACE)	+= stacktrace.o, obj-$(CONFIG_FUNCTION_TRACER)	+= ftrace.o mcount.o, obj-$(CONFIG_KGDB)		+= kgdb.o, obj-y	+= entry.o. There are no self-tests here; validation is whether Kbuild produces the expected objects and whether the resulting architecture image links and boots.
