# Research: sources/linux/drivers/acpi/acpica/Makefile

## Purpose
This Makefile is the ACPICA aggregation point inside the Linux ACPI tree. It decides which ACPICA translation units are compiled, which compiler flags they share, and how they are folded into the single `acpi.o` namespace used by the kernel build.

## Important APIs/Data Structures
- `ccflags-y := -D_LINUX -DBUILDING_ACPICA` establishes the kernel-flavored ACPICA compilation environment.
- `ccflags-$(CONFIG_ACPI_DEBUG) += -DACPI_DEBUG_OUTPUT` gates debug instrumentation.
- `obj-y += acpi.o` and the many `acpi-y += ...` lists define the subsystem composition.
- Conditional blocks such as `acpi-$(CONFIG_PCI) += hwpci.o` and `acpi-$(CONFIG_ACPI_DEBUGGER) += ...` express feature-dependent object ownership.

## Control Flow
The build proceeds by grouping ACPICA objects by subsystem: dispatcher (`ds*`), events (`ev*`), interpreter (`ex*`), hardware (`hw*`), namespace (`ns*`), parser (`ps*`), resources (`rs*`), tables (`tb*`), utilities (`ut*`), and optionally debugger code (`db*`). Kbuild then links those objects into `acpi.o`, which is used so ACPICA module parameters live under the unified ACPI namespace.

## Dependencies
It depends on Kbuild semantics, Linux config symbols, and the ACPICA source layout matching the object lists. The warning suppression for `tbfind.o` shows localized compiler-compatibility handling.

## Integration Points
Every header and source file in this ACPICA subset is integrated through this Makefile. It is also the place where optional debugger, PCI, and future-use code become reachable in the kernel image.

## Risks
The main risks are object-list drift and configuration skew: forgetting to list a new ACPICA file, misplacing a file into the wrong feature gate, or changing headers without rebuilding all dependent objects. Because it aggregates many subsystems, small mistakes here can silently drop whole execution paths from the build.

## Test/Build Signals
This file itself is the build signal. Successful kernel compilation and correct `CONFIG_*`-driven object selection are the relevant checks. The split into subsystem-prefixed object groups makes it easier to map link or compile failures back to a functional area.
