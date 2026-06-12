# Research: sources/linux/drivers/memory/tegra/tegra210-mc.h

## Purpose
This header provides Tegra210 memory-controller register offsets that are shared by Tegra210 MC/EMC code. It is mainly a register-offset catalog for latency allowance, PTSA rate, EMEM arbitration, and dynamic hysteresis controls.

## Important APIs and Data Structures
- The file exports preprocessor constants only; there are no functions or structs.
- `MC_LATENCY_ALLOWANCE_*` offsets identify per-client latency allowance registers for display, AVPC, HC, CPU, NVENC, PPCS, ISP, XUSB, TSEC, VIC, VI, GPU, SDMMC, and NVDEC clients.
- `MC_MLL_MPCORER_PTSA_RATE`, `MC_FTOP_PTSA_RATE`, and `MC_PTSA_GRANT_DECREMENT` describe PTSA-related control registers.
- `MC_EMEM_ARB_*` offsets cover DRAM arbitration timing, refresh priority/bank controls, and dynamic hysteresis timeout utilities.

## Control Flow
There is no runtime control flow in this header. It supports other files that read or write Tegra210 MC registers during bandwidth tuning, latency allowance programming, and EMC timing transitions.

## Dependencies
- Includes local `mc.h`, which supplies common Tegra memory-controller types and register helpers.
- Uses no external libraries beyond the normal C preprocessor include guard.

## Integration Points
- Tegra210 MC client tables in `tegra210.c` use latency allowance offsets matching the same hardware register block.
- Tegra210 EMC code can use these offsets when timing tables include memory-controller burst registers or arbitration settings.
- Device-tree memory-client IDs and common Tegra MC reset/SMMU code rely on matching register semantics.

## Risks
- Offset mistakes can redirect latency or arbitration writes to unrelated MC registers.
- The header intentionally has no validation; correctness depends on SoC reference-manual alignment and call-site use.
- Duplicating offsets elsewhere would make future fixes error-prone.

## Test and Build Signals
- Build signal is successful compilation of Tegra210 memory-controller code including this header.
- Runtime signals include correct latency allowance programming, stable interconnect bandwidth behavior, and no MC decode/security faults caused by bad register access.
