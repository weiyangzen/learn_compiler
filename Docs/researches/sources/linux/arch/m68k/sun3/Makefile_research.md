# Research: sources/linux/arch/m68k/sun3/Makefile

## Purpose
This make fragment controls how `sources/linux/arch/m68k/sun3/Makefile` contributes objects or build artifacts to its architecture subtree. It is a build-selection file rather than a runtime implementation.

## Important APIs/Data Structures
Build-facing directives: obj-y	:= sun3ints.o sun3dvma.o idprom.o, obj-$(CONFIG_SUN3) += config.o mmu_emu.o leds.o dvma.o intersil.o prom/. These lines are the effective API because they decide which objects, generated files, or subdirectories become visible to Kbuild.

## Control Flow
Kbuild evaluates the assignments in declaration order: obj-y	:= sun3ints.o sun3dvma.o idprom.o, obj-$(CONFIG_SUN3) += config.o mmu_emu.o leds.o dvma.o intersil.o prom/. Runtime behavior is indirect and depends on the objects selected here being compiled into later link steps.

## Dependencies
Dependencies are primarily Kbuild-level: the objects or generated files named here must exist and satisfy the selected configuration symbols.

## Integration Points
Integration occurs by object selection: every listed object or subdirectory becomes part of the architecture image only if this file’s assignments remain aligned with configuration state.

## Risks
Build-rule drift is the main risk: adding or renaming objects elsewhere without updating this file can silently exclude required code or generated headers from the final image.

## Test/Build Signals
Build inclusion is explicit through obj-y	:= sun3ints.o sun3dvma.o idprom.o, obj-$(CONFIG_SUN3) += config.o mmu_emu.o leds.o dvma.o intersil.o prom/. There are no self-tests here; validation is whether Kbuild produces the expected objects and whether the resulting architecture image links and boots.
