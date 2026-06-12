# Research: sources/linux/drivers/scsi/mvsas/mv_chips.h

## Purpose
Provides shared low-level register access helpers and inline hardware operations for mvsas chip-family implementation files.

## Important APIs/Data Structures
Defines MMIO and I/O port helper macros `mr32`, `mw32`, `mw32_f`, `iow32`, `ior32`, and related widths. Inline APIs cover command-register access (`mvs_cr32`, `mvs_cw32`), PHY control, port config/VSR/IRQ access, common PHY tuning (`mvs_phy_hacks`), SATA and full interrupt helpers (`mvs_int_sata`, `mvs_int_full`), TX/RX ring updates, PRD size/count queries, PCIe usage reporting, and max link-rate reporting.

## Control Flow
The helpers route per-port register accesses to different register windows for ports below and above 4, add delays after address selects, clear SATA register-set interrupts, process full interrupts by reading central status, draining RX completions, dispatching per-port events, handling NCQ/SRS conditions, and acknowledging the interrupt status. `mvs_show_pcie_usage` reports link width/speed for the first non-SoC core.

## Dependencies
Must be included after a family register header (`mv_64xx.h` or `mv_94xx.h`) so names such as `MVS_CMD_ADDR`, `MVS_P0_CFG_DATA`, `MAX_SG_ENTRY`, and `MAX_LINK_RATE` are defined. It depends on `struct mvs_info`, `MVS_CHIP_DISP`, common mvsas interrupt functions, PCI config access, and MMIO primitives.

## Integration Points
Included by both `mv_64xx.c` and `mv_94xx.c`. The inline helpers form the shared implementation behind many `struct mvs_dispatch` callbacks and reduce duplication between chip families.

## Risks
Because the helper macros close over a local variable named `regs`, callers must define it with the expected base address. Port split logic assumes the family's register layout matches the below-4/above-4 convention. Inline interrupt helpers call common functions outside this header, so include order and symbol availability matter.

## Test/Build Signals
Build both chip family source files to catch missing family-specific register definitions. Runtime validation should exercise ports 0-7, command register access, VSR address/data sequences, full interrupt dispatch, PCIe usage logging, and PRD size/count values for each family.
