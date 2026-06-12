# Research: sources/linux/drivers/hwtracing/coresight/coresight-trbe.h

## Purpose
This header provides TRBE hardware helper functions for feature detection, status decoding, and safe access to TRBE system registers used by the TRBE CoreSight sink driver.

## Important APIs/Data Structures
Key helpers include `is_trbe_available()`, `is_trbe_enabled()`, `get_trbe_ec()`, `get_trbe_bsc()`, `clr_trbe_irq()`, status predicates such as `is_trbe_irq()`, `is_trbe_wrap()`, `is_trbe_abort()`, capability helpers such as `get_trbe_flag_update()` and `is_trbe_programmable()`, alignment extraction through `get_trbe_address_align()`, and pointer accessors for TRBPTR, TRBLIMITR, and TRBBASER.

## Control Flow
The helpers are inline wrappers around system register reads and writes. The C driver uses them during CPU probe to determine feature support and alignment, during enable/disable to program base/write/limit pointers, and during IRQ/update paths to classify TRBE status and clear interrupt state.

## Dependencies
The header depends on arm64 system register definitions, CPU feature extraction helpers, platform device and IRQ infrastructure headers, CoreSight ETM perf declarations, and ACPI/OF matching constants for TRBE platform discovery.

## Integration Points
It is included by `coresight-trbe.c` and supplies the low-level register contract for that file. It also names the ACPI platform ID through `ARMV8_TRBE_PDEV_NAME` when ACPI support is enabled through included headers.

## Risks
These helpers directly access system registers, so they must only be called on CPUs where TRBE is implemented and programmable. Several setters warn if TRBE is enabled or if addresses are not aligned; callers must preserve those preconditions. Misinterpreting status or exception-class fields can turn fatal faults into spurious events or lose trace data.

## Test/Build Signals
Build signals include availability of arm64 TRBE register constants and CoreSight perf headers. Runtime signals include correct feature detection from `ID_AA64DFR0_EL1`, valid alignment values from `TRBIDR_EL1`, clean pointer programming warnings, and accurate IRQ/status classification during trace sessions.
