# Research: sources/linux/drivers/usb/host/fhci-dbg.c

## Purpose
`fhci-dbg.c` implements debug support for the Freescale QUICC Engine USB Host Controller driver. It tracks USB interrupt cause counts and creates debugfs files that expose controller registers and accumulated interrupt statistics.

## Important APIs/Data Structures
- `fhci_dbg_isr()` increments `fhci->usb_irq_stat[]` counters for each set USB event bit, using index 12 for the special `usb_er == -1` idle-only path.
- `fhci_dfs_regs_show()` formats core QE USB controller registers and current line/bus state through a `seq_file`.
- `fhci_dfs_irq_stat_show()` formats interrupt counters for RXB, TXB, BSY, SOF, TXE0-3, IDLE, RESET, SFT, MSF, and IDLE_ONLY.
- `DEFINE_SHOW_ATTRIBUTE()` creates file operations for both debugfs show functions.
- `fhci_dfs_create()` creates a per-device debugfs directory under `usb_debug_root` and adds `regs` and `irq_stat` files.

## Control Flow
The FHCI interrupt path can call `fhci_dbg_isr()` with a hardware event mask or `-1`; the function increments counters and returns. Debugfs reads call the corresponding `seq_file` show function, read registers through `in_8()`/`in_be16()`, query bus state through `fhci_ioports_check_bus_state()`, and print values. During FHCI setup, `fhci_dfs_create()` creates the debugfs directory and files with the FHCI HCD as private data.

## Dependencies
The file depends on `fhci.h` for `struct fhci_hcd`, register layout `struct qe_usb_ctlr`, `fhci_to_hcd()`, and `fhci_ioports_check_bus_state()`. It also depends on Linux debugfs, seq_file, USB HCD state, `usb_debug_root`, and big-endian register accessors.

## Integration Points
This file integrates with the FHCI driver rather than the EHCI core. Its debugfs directory is named after the controller device and rooted under USB debugfs. Interrupt statistics rely on the main FHCI ISR passing hardware event masks consistently. Register output provides low-level diagnostics for FHCI controller state and line status.

## Risks
The interrupt-stat array must have at least 13 entries; this file assumes indices 0 through 12 are valid. Debugfs creation return values are not checked, which is typical for optional diagnostics but means missing files may be silent. Register reads occur when userspace reads debugfs; callers must ensure the controller register mapping remains valid for the debugfs file lifetime. The event bit mapping in output must stay aligned with hardware event definitions.

## Test/Build Signals
Build signals include FHCI driver support, debugfs, seq_file, and QE USB register definitions. Runtime validation includes debugfs directory creation under USB debug root, readable `regs` and `irq_stat` files, counters increasing after interrupts, correct `IDLE_ONLY` accounting for `usb_er == -1`, and no faults reading registers while the device is active.
