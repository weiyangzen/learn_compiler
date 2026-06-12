# Research: sources/linux/arch/mips/ath79/common.c

## Purpose
This file contains shared ath79 register-base state and low-level helpers for DDR write-buffer flushing, PCI window setup, and device reset control.

## Important APIs/Data Structures
- Exported global frequencies: `ath79_cpu_freq`, `ath79_ahb_freq`, and `ath79_ddr_freq`.
- Shared MMIO bases: `ath79_pll_base`, `ath79_reset_base`, and DDR-related internal bases.
- `ath79_ddr_ctrl_init()`, `ath79_ddr_wb_flush()`, and `ath79_ddr_set_pci_windows()`.
- Reset helpers `ath79_device_reset_set()` and `ath79_device_reset_clear()` protected by `ath79_device_reset_lock`.

## Control Flow
`ath79_ddr_ctrl_init()` maps the DDR controller block and chooses register offsets based on SoC generation. `ath79_ddr_wb_flush()` triggers and polls the flush register twice because hardware requires a double flush. `ath79_ddr_set_pci_windows()` programs the PCI aperture offsets for SoCs that expose the window registers. Reset helpers pick the appropriate reset-module register for the current SoC family, then atomically set or clear requested bits under a spinlock.

## Dependencies
- ath79 SoC-family predicate helpers and register definitions.
- Linux MMIO and spinlock support.

## Integration Points
These helpers are used by other ath79 platform components and drivers that need safe reset sequencing or DDR/PCI window maintenance.

## Risks
- The SoC-family switch statements end in `BUG()` for unknown hardware, so stale detection logic can crash the kernel.
- DDR flush/register offsets vary by generation; a mismatch would break write-buffer draining or PCI window programming.

## Test/Build Signals
- Runtime checks include successful peripheral resets and stable operation after explicit DDR flushes.
- PCI-capable systems rely on `ath79_ddr_set_pci_windows()` behaving correctly.
