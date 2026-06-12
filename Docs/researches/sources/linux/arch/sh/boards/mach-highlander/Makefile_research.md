# Research: sources/linux/arch/sh/boards/mach-highlander/Makefile

## Purpose
This board-local make fragment decides which objects are linked for `mach-highlander`. It is the build-time switchboard for bringing in board setup, IRQ, suspend, LCD, GPIO, or helper code through entries such as `obj-y				:= setup.o`, `obj-$(CONFIG_SH_R7780RP)	+= irq-r7780rp.o`, `obj-$(CONFIG_SH_R7780MP)	+= irq-r7780mp.o`, `obj-$(CONFIG_SH_R7785RP)	+= irq-r7785rp.o pinmux-r7785rp.o`, ....

## Important APIs/data structures
The key data here are the `obj-*` assignments, especially `obj-y				:= setup.o`, `obj-$(CONFIG_SH_R7780RP)	+= irq-r7780rp.o`, `obj-$(CONFIG_SH_R7780MP)	+= irq-r7780mp.o`, `obj-$(CONFIG_SH_R7785RP)	+= irq-r7785rp.o pinmux-r7785rp.o`, `obj-$(CONFIG_PUSH_SWITCH)	+= psw.o`. They form the dependency graph between Kconfig selections and the final linked board support objects.

## Control flow
There is no runtime control flow. Kbuild evaluates the `obj-*` lines, resolves `CONFIG_*` conditions, and then compiles or omits the referenced objects before link time.

## Dependencies
The only dependencies are Kbuild itself and the `CONFIG_*` symbols referenced in conditional object lines. Any object named here must also exist in the same board directory or the build will fail.

## Integration points
Its integration point is Kbuild: the objects selected here are linked into the board support image and become available to initcalls, machine vectors, and driver probes defined in those source files.

## Risks
The main risk is silent feature skew: a wrong `obj-*` condition can omit required board code or pull in the wrong variant while still letting the directory compile. Because these fragments are tiny, review tends to focus on syntax and miss semantic mismatches between Kconfig symbols and hardware revision intent.

## Test/build signals
The main build signal is whether Kbuild can resolve every object named here for the selected `CONFIG_*` combinations. A successful board build and link under the matching configuration is the practical validation for this file.
