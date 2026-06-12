# Research: sources/linux/arch/powerpc/platforms/pseries/Makefile

## Purpose
This Makefile assembles the pSeries platform object list and applies a few build-time policy tweaks, including debug logging flags and KASAN exclusions for real-mode-sensitive objects.

## Important APIs/data structures
The important elements are the object lists: unconditional `obj-y` for the core platform and `obj-$(CONFIG_...)` conditionals for optional components such as `hotplug-cpu.o`, `hotplug-memory.o`, `hvconsole.o`, `hvcserver.o`, `hvCall_inst.o`, `cmm.o`, `htmdump.o`, `io_event_irq.o`, `ibmebus.o`, and `cc_platform.o`. `ccflags-$(CONFIG_PPC_PSERIES_DEBUG) += -DDEBUG` is the main compile-flag hook.

## Control flow
Kbuild always compiles the `obj-y` core when `CONFIG_PPC_PSERIES` is enabled. Conditional symbols from Kconfig then append feature-specific objects. The final section disables KASAN instrumentation for `ras.o` and `kexec.o` because those files operate in contexts where KASAN is unsafe.

## Dependencies
This file depends on Kbuild and the Kconfig symbols declared in the platform Kconfig. It also reflects dependencies on external subsystems by only adding objects when matching architecture or feature symbols are enabled.

## Integration points
This file is the build-time integration layer between Kconfig and the implementation files in `arch/powerpc/platforms/pseries/`. It determines whether code such as `cc_platform.c`, `htmdump.c`, or `io_event_irq.c` can participate in the final kernel image or as modules.

## Risks
The Makefile itself is simple, but incorrect symbol wiring here can silently drop platform code from the build. The debug flag is coarse-grained and can materially change log volume across many files at once. KASAN opt-outs are necessary but also reduce sanitization coverage for code paths that are hard to test.

## Test/build signals
`make V=1` or object inspection in the build tree will show whether entries are included as expected. The presence of `-DDEBUG` under `CONFIG_PPC_PSERIES_DEBUG` and omission of KASAN for the named objects are the clearest direct signals from this file.
