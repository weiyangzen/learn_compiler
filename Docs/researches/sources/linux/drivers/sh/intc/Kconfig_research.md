# Research: sources/linux/drivers/sh/intc/Kconfig

## Purpose
Declares configuration symbols for the SuperH interrupt-controller framework and optional INTC features.

## Important APIs/Data Structures
Symbols are `SH_INTC`, `INTC_USERIMASK`, `INTC_BALANCING`, and `INTC_MAPPING_DEBUG`. `SH_INTC` selects `IRQ_DOMAIN`.

## Control Flow
There is no runtime control flow. Kconfig exposes optional features only inside `if SH_INTC`, with dependencies controlling whether each option is visible/selectable.

## Dependencies
`INTC_USERIMASK` depends on SH-4A SuperH or compile testing. `INTC_BALANCING` depends on SMP, SuperH, and SH-X3. `INTC_MAPPING_DEBUG` depends on debugfs.

## Integration Points
The selected symbols feed `drivers/sh/intc/Makefile`, enabling `balancing.o`, `userimask.o`, and `virq-debugfs.o` in addition to the INTC core objects.

## Risks
Incorrect dependencies can expose hardware-specific options on unsupported machines. Since `SH_INTC` selects `IRQ_DOMAIN`, disabling or altering it affects irqdomain availability for the core.

## Test/Build Signals
Configuration tests should verify base INTC builds with `SH_INTC`, userimask with compile-test or SH-4A, balancing only on SMP SH-X3, and debug mapping only when `DEBUG_FS` is available.
