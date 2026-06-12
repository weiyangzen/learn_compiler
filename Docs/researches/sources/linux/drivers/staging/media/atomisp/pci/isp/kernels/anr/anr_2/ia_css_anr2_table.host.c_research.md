# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/anr/anr_2/ia_css_anr2_table.host.c

## Purpose
This file defines the default ANR2 threshold table.

## Important APIs/Data Structures
It exports `default_anr_thres`, a `struct ia_css_anr_thres` containing 13 groups of 64 signed 16-bit threshold values. A disabled `#else` block contains an all-zero alternative.

## Control Flow
There is no runtime flow. The active `#if 1` initializer is compiled into the binary and used as a default configuration source.

## Dependencies
It includes `system_global.h`, `ia_css_types.h`, and `ia_css_anr2_table.host.h`.

## Integration Points
ANR2 host defaults feed `ia_css_isp_parameters`, then `ia_css_anr2_vmem_encode()` transfers them to VMEM.

## Risks
The large literal table is hard to audit and not self-describing. The compile-time `#if 1` alternative suggests generated or tuned data; accidental edits can degrade image quality.

## Test/Build Signals
Build validates initializer size against `struct ia_css_anr_thres`. Runtime signals are stable default ANR2 image quality and no threshold table overrun.
