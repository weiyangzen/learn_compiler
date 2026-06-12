# Research: sources/linux/drivers/sh/intc/Makefile

## Purpose
Defines the object composition of the SH INTC subsystem.

## Important APIs/Data Structures
The base object list is `access.o chip.o core.o handle.o irqdomain.o virq.o`. Optional objects are `balancing.o`, `userimask.o`, and `virq-debugfs.o`.

## Control Flow
There is no runtime control flow. Kbuild compiles the base objects whenever the directory is entered and adds optional feature files based on Kconfig symbols.

## Dependencies
Depends on `CONFIG_SH_INTC` from the parent makefile and optional symbols `CONFIG_INTC_BALANCING`, `CONFIG_INTC_USERIMASK`, and `CONFIG_INTC_MAPPING_DEBUG`.

## Integration Points
Groups the internal INTC implementation behind one directory-level build. The base files share `internals.h`; optional files hook into the same exported internal functions and globals.

## Risks
The base object set is tightly coupled: removing one can break symbols used across files. Optional files depend on the stubs or declarations in `internals.h` matching their Kconfig guards.

## Test/Build Signals
Build base INTC, then enable each optional symbol individually and together. Link failures here are good indicators of mismatched internal prototypes or Kconfig guards.
