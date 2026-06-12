# Research: sources/linux/drivers/spi/spi-bcm-qspi.h

## Purpose
This header defines the shared interface between the Broadcom QSPI common core and SoC wrapper drivers. It centralizes interrupt mask definitions, endian-aware register accessors, interrupt-controller callbacks, and exported common probe/remove/PM declarations.

## Important APIs/Data Structures
`struct bcm_qspi_soc_intc` is the key integration structure: wrapper drivers may provide interrupt acknowledge, enable/disable, and status callbacks for SoCs that route QSPI events through custom interrupt logic. The header declares `bcm_qspi_probe`, `bcm_qspi_remove`, and `bcm_qspi_pm_ops`. It also defines interrupt event constants (`MSPI_DONE`, `BSPI_DONE`, `BSPI_ERR`, `MSPI_BSPI_DONE`), mask groups for BSPI LR events and MSPI events, and helper functions `bcm_qspi_readl`, `bcm_qspi_writel`, and `get_qspi_mask`.

## Control Flow
The header has no driver entry flow, but wrapper files call the declared common probe/remove functions and pass optional `struct bcm_qspi_soc_intc` hooks. The common driver uses `get_qspi_mask` to translate logical interrupt classes into hardware masks, and `bcm_qspi_readl`/`bcm_qspi_writel` on every register access where endianness is SoC-dependent.

## Dependencies
The header depends on Linux types and I/O helpers through `<linux/types.h>` and `<linux/io.h>`, plus forward declarations for `struct platform_device` and `struct dev_pm_ops`. It is included by both the common QSPI core and wrapper drivers such as `spi-brcmstb-qspi.c`.

## Integration Points
SoC wrappers integrate by including this header, matching their compatible strings, and forwarding probe/remove/PM operations to the common driver. SoCs with interrupt controller indirection can fill the function pointers; wrappers without such indirection pass NULL and let the common core request direct interrupts.

## Risks
The logical interrupt constants are bit values, not ordinal ids, and `get_qspi_mask` switches on those exact values. Passing a combined or unknown type returns zero and could leave interrupts unmasked or unacknowledged. Endian handling is centralized here, so any caller bypassing these helpers would risk wrong register byte order on big-endian devices.

## Test/Build Signals
Build signals include successful inclusion from common and wrapper QSPI files and exported `bcm_qspi_pm_ops` resolution. Runtime signals include correct interrupt masking for MSPI-only, BSPI-only, error, and combined cases, plus register access correctness on both little-endian and big-endian device-tree configurations.
