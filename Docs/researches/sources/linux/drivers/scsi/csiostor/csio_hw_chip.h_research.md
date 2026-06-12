# Research: sources/linux/drivers/scsi/csiostor/csio_hw_chip.h

## Purpose
`csio_hw_chip.h` isolates chip-family constants and chip-specific operation hooks for Chelsio T5/T6 FCoE adapters. It lets common hardware code call through a `struct csio_hw_chip_ops` table for register-window setup, PCIe interrupt handling, flash configuration lookup, memory reads, and debugfs external-memory setup.

## Important APIs/Data Structures
The file defines chip identifiers such as `CSIO_HW_T5`, `CSIO_T5_FCOE_ASIC`, `CSIO_HW_T6`, and `CSIO_T6_FCOE_ASIC`, firmware/config file names, register-map size, chip revision helpers, and `enum chip_type`. `struct fw_info` packages firmware identity and expected header data. `enum { MEM_EDC0, MEM_EDC1, MEM_MC, MEM_MC0, MEM_MC1 }` names adapter memory regions, while `MEMWIN_APERTURE` and `MEMWIN_BASE` describe the PCIe memory window.

The central API is `struct csio_hw_chip_ops`, whose methods are implemented for T5 by `csio_hw_t5.c` and exposed as `t5_ops`.

## Control Flow
This header has no direct execution. During hardware initialization, common code assigns `hw->chip_ops` based on the detected ASIC family. Later paths call those function pointers for chip-specific work: memory-window programming before adapter memory access, PCIe slow-interrupt decoding, serial-flash configuration address selection, memory dumps through debugfs, and EDC/MC reads.

## Dependencies
It depends on `csio_defs.h`, Chelsio firmware API headers, and firmware version macros. It also assumes PCI device IDs via `CSIO_DEVICE()` and Chelsio register/memory conventions used by the T5/T6 implementation files.

## Integration Points
`csio_hw.h` embeds `struct csio_hw_chip_ops *chip_ops` in `struct csio_hw`. `csio_hw_t5.c` provides `t5_ops`. `csio_init.c` calls chip ops in debugfs memory reads and setup. Hardware slow-interrupt code outside this header uses `chip_pcie_intr_handler` as part of fatal/nonfatal PCIe error handling.

## Risks
The chip ID helpers only check the coarse T5/T6 family value; wrong masking or device matching can bind the wrong operation table. Memory-region identifiers are used indirectly in debugfs private data and chip memory readers, so changing enum values can break memory-file behavior. Firmware file names and interface version macros must stay aligned with the bundled firmware API headers.

## Test/Build Signals
Build should verify the T5/T6 firmware header macros resolve and `t5_ops` matches every operation pointer. Runtime signals include correct chip detection, successful firmware/config file selection, working debugfs `edc*`/`mc*` memory files, and chip-specific PCIe interrupt messages when injected or reported by hardware.
