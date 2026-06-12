# Research: sources/linux/drivers/platform/x86/intel/pmc/adl.c

## Purpose
This file defines Alder Lake PMC register maps and named bit mappings for the Intel PMC core driver.

## Important APIs/Data Structures
Static `pmc_bit_map` arrays describe PFEAR, LTR show, clock source status, power-gating status, D3 status, VNN request status, and miscellaneous low-power-mode status bits. `adl_lpm_maps` collects low-power status maps. `adl_reg_map` is the exported register map, and `adl_pmc_dev` points to it with Cannonlake-style suspend/resume hooks.

## Control Flow
There is no active runtime logic in this file. The PMC core uses the data tables to decode MMIO/MSR status registers, expose debug information, apply LTR ignore limits, and access low-power residency/status offsets.

## Dependencies
The file depends on constants and common maps from `core.h` and other PMC generation files, including CNP/TGL offsets, MSR maps, and suspend/resume helpers.

## Integration Points
`adl_pmc_dev` is consumed by PMC core device matching outside this file. The maps translate raw Alder Lake PMC bits into human-readable names in debugfs or platform diagnostics.

## Risks
Bit names and offsets must match Alder Lake hardware. Shared CNP/TGL constants are reused, so changes in common definitions can affect Alder Lake decode. Missing or wrong map entries lead to misleading low-power diagnostics rather than obvious build failures.

## Test/Build Signals
Build signal is successful linkage into `intel_pmc_core`. Runtime signals include correct Alder Lake PMC debugfs output for PFEAR, LTR, LPM, D3, and residency counters, and functional suspend/resume callbacks.
