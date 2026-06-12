# Research: sources/linux/drivers/net/wireless/ti/wl1251/io.c

## Purpose
`io.c` provides address translation and partition setup for wl1251 target memory/register access. It hides bus-specific read/write operations behind `wl->if_ops` and maps firmware physical addresses into the chip's virtual host access windows.

## Important APIs/Data Structures
Public APIs are `wl1251_mem_read()`, `wl1251_mem_write()`, `wl1251_mem_read32()`, `wl1251_mem_write32()`, `wl1251_reg_read32()`, `wl1251_reg_write32()`, and `wl1251_set_partition()`. The file uses `struct wl1251_partition_set` and a local ACX register translation table indexed by `enum wl12xx_acx_int_reg`.

## Control Flow
Register reads under `REGISTERS_BASE` are treated as abstract ACX register IDs and resolved through `wl1251_io_reg_table`; absolute register addresses are translated directly. Memory addresses are translated by subtracting `wl->physical_mem_addr` and adding `wl->virtual_mem_addr`. `wl1251_set_partition()` adjusts overlapping or oversized partitions, stores physical/virtual bases in `struct wl1251`, writes the partition structure to hardware access registers, and frees the temporary buffer.

## Dependencies
It depends on `wl1251.h` for bus callbacks and partition state, `reg.h` for base addresses/register IDs, and `io.h` for exported declarations and inline 32-bit accessors.

## Integration Points
Boot, command, ACX, TX, RX, and power-save code use these helpers instead of calling bus operations directly. SPI and SDIO implementations provide the concrete `if_ops`.

## Risks
Address translation returns negative error values for bad abstract registers, but the 32-bit wrappers do not surface those errors distinctly from addresses. Partition truncation is logged but silent to callers. Incorrect partition state can corrupt firmware memory accesses.

## Test/Build Signals
Build validates helper signatures. Runtime signals include successful boot partition changes, correct firmware mailbox access, and absence of "address out of range" or partition overlap diagnostics.
