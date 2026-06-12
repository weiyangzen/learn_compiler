# Research: sources/linux/drivers/nvmem/imx-ocotp-ele.c

## Purpose
This file implements a read-only i.MX9 OCOTP/ELE NVMEM provider that exposes readable fuse regions while masking ELE-owned or invalid fuse words.

## Important APIs/data structures
The file defines `enum fuse_type`, `struct ocotp_map_entry`, `struct ocotp_devtype_data`, and `struct imx_ocotp_priv`. Match data describes register offset, total size, and ranges marked as FSB, ELE, ECC, or invalid. `imx_ocotp_reg_read()` is the provider read callback, and `imx_ocotp_cell_pp()` post-processes MAC address cells.

## Control flow
Probe selects SoC match data, maps registers, fills a read-only NVMEM config named `ELE-OCOTP`, enables legacy fixed OF cells and DT cell fixups, initializes a mutex, and registers NVMEM. Reads clamp length to device size, allocate a rounded temporary buffer, lock, classify each word, return zero for invalid/ELE words, mask ECC words to 16 bits, copy requested bytes after offset alignment, unlock, and free the buffer.

## Dependencies
The driver depends on OF/platform matching, MMIO, NVMEM provider APIs, mutexes, and Ethernet address constants for MAC post-processing.

## Integration points
It binds to `fsl,imx93-ocotp`, `fsl,imx94-ocotp`, and `fsl,imx95-ocotp`. Device-tree fixed cells are adjusted to word-aligned raw lengths and can use `mac-address` post-processing. Consumers see inaccessible ELE regions as zero-filled reads.

## Risks
The hardware range map must stay accurate; wrong classifications can expose protected words or hide valid words. The MAC post-process reverses byte order for cells named `mac-address`, which must match board data conventions. Offset clamping avoids overread but still returns success after shortening requests.

## Test/build signals
Build signals require `CONFIG_NVMEM_IMX_OCOTP_ELE`, OF, and MMIO. Runtime signals include successful compatible-specific size selection, zero reads over ELE ranges, 16-bit-masked ECC reads, and correct fixed-cell MAC address output.
