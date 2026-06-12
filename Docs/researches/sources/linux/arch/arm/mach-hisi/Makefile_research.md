# Research: sources/linux/arch/arm/mach-hisi/Makefile

## Purpose
- This Makefile wires `mach-hisi` sources into the HiSilicon ARM machine build.
- It expresses which translation units are always compiled and which ones are conditional on Kconfig symbols such as SoC, PM, CPU idle, SMP, or hotplug support.

## Important APIs/Data Structures
- Key object-selection rules include `obj-y += hisilicon.o`, `obj-$(CONFIG_MCPM) += platmcpm.o`, `obj-$(CONFIG_SMP) += platsmp.o hotplug.o`.
- Conditional variables and `obj-$(CONFIG_...)` expressions are the important interfaces because they decide which low-level platform objects reach the final image.

## Control Flow
- There is no runtime control flow. Kbuild evaluates the conditional assignments and expands them into the list of objects to compile and link for the chosen configuration.
- The ordering in this file also affects which machine helpers are present to satisfy symbol references in the rest of the directory.

## Dependencies
- This file depends on the Kconfig symbols referenced in its `obj-$(CONFIG_...)` selectors and on the corresponding source files existing under the same directory.
- It also depends on transitive linker relationships between the selected objects, especially around PM, SMP, and interrupt-controller support.

## Integration Points
- Its integration point is the ARM arch-level Kbuild recursion that enters this directory when the parent architecture symbol is enabled.
- Every C or assembly file listed here is effectively integrated through this Makefile, so editing it changes the machine support composition without touching code paths directly.

## Risks
- A seemingly small build-graph change here can silently add or remove entire machine features because the file controls object selection instead of runtime branching.
- Configuration drift is the main risk: machine support may still compile while dropping PM, SMP, IRQ, or DT helpers that other files assume are present.

## Test/Build Signals
- The immediate build signal is whether Kbuild expands the listed object selections and produces the expected machine objects for the enabled SoC symbols.
- Failures typically show up as unresolved references when a selected object expects helpers that were not pulled in by the surrounding configuration.
