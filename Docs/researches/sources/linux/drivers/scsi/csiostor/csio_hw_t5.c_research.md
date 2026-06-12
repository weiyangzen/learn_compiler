# Research: sources/linux/drivers/scsi/csiostor/csio_hw_t5.c

## Purpose
`csio_hw_t5.c` implements the T5 chip-specific operations behind `struct csio_hw_chip_ops`. It programs the T5 PCIe memory window, decodes T5 PCIe parity/error interrupts, identifies the flash configuration location, reads MC/EDC memory through BIST backdoors, reads or writes adapter memory through PCIe windows, and creates debugfs files for T5 external memory.

## Important APIs/Data Structures
The exported object is `struct csio_hw_chip_ops t5_ops`. Local functions include `csio_t5_set_mem_win()`, `csio_t5_pcie_intr_handler()`, `csio_t5_flash_cfg_addr()`, `csio_t5_mc_read()`, `csio_t5_edc_read()`, `csio_t5_memory_rw()`, and `csio_t5_dfs_create_ext_mem()`.

The file uses `struct intr_info` arrays to describe PCIe interrupt status bits, T5 memory-window registers under `PCIE_MEM_ACCESS_REG()`, MC/EDC BIST registers, `MEM_EDC*`/`MEM_MC*` region IDs, and debugfs helper `csio_add_debugfs_mem()`.

## Control Flow
Memory-window setup writes `PCIE_MEM_ACCESS_BASE_WIN_A` with the T5-relative `MEMWIN_BASE` and configured aperture, then reads it back to flush the update. PCIe interrupt handling passes a table of fatal and nonfatal cause bits to `csio_handle_intr_status()` and escalates fatal errors with `csio_hw_fatal_err()`.

MC and EDC reads verify BIST is idle, program an aligned 64-byte read, wait for `START_BIST_F` to clear through `csio_hw_wait_op_done_val()`, then copy 16 data words and optional ECC. `csio_t5_memory_rw()` validates 32-bit alignment, computes the global adapter-memory offset for EDC/MC regions, slides the PCIe memory window over the requested range, and performs 32-bit reads or writes. Debugfs setup checks enabled external memory bits and creates `mc0`/`mc1` files sized from hardware registers.

## Dependencies
This file depends on `csio_hw.h` and `csio_init.h`, T5/T4 register macros, firmware memory layout conventions, register accessors, debug logging, and the common wait and interrupt-status helpers declared elsewhere in the driver.

## Integration Points
The common hardware layer calls `t5_ops` through `hw->chip_ops`. `csio_init.c` relies on the MC/EDC read methods for debugfs memory file reads and on `chip_dfs_create_ext_mem()` for external memory files. Slow interrupt handling calls the PCIe interrupt hook, and firmware/config loading uses the flash configuration address hook.

## Risks
Memory operations require 32-bit aligned addresses and lengths; callers that pass unaligned data get `-EINVAL`. The BIST paths assume no other user is running a memory BIST and return `-EBUSY` otherwise. PCIe memory-window programming must read back registers to flush posted writes. Incorrect `mtype` or memory-size interpretation can read from the wrong adapter memory region. PCIe interrupt cause-table entries marked fatal invoke adapter fatal-error handling.

## Test/Build Signals
Build coverage requires all T5 register macros and `struct csio_hw_chip_ops` fields to match. Runtime signals include successful memory-window setup during init, nonempty debugfs memory reads for enabled EDC/MC regions, sane `mc0`/`mc1` file sizes, correct `-EBUSY` behavior if BIST is active, and fatal PCIe interrupt logging followed by hardware fatal handling.
