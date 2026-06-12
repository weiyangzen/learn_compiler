# Research: sources/linux/arch/s390/hypfs/hypfs_diag.c

## Purpose
This file implements the DIAG 204 side of hypfs. It probes which DIAG 204 data format and subcode are supported on the running machine, manages a reusable buffer for hypervisor information, exposes a debugfs snapshot file for the extended format, and bridges into the optional hypfs filesystem support.

## Important APIs/Data Structures
Important state includes diag204_store_sc, diag204_info_type, diag204_buf, and diag204_buf_pages. Exported functions are diag204_get_info_type, diag204_get_buffer, diag204_store, hypfs_diag_init, and hypfs_diag_exit. Local structures dbfs_d204_hdr and dbfs_d204 define the debugfs snapshot format, while dbfs_file_d204 describes the file registration callback set.

## Control Flow
diag204_probe first tries the extended format by allocating a sized buffer and testing subcode 7, then subcode 6, and finally falls back to the simple format with subcode 4 if the extended probes fail. diag204_store repeatedly issues the selected diagnose call until it succeeds or a non-busy error occurs, sleeping interruptibly on EBUSY. dbfs_d204_create allocates a page-aligned output buffer with a small header, stores fresh DIAG 204 data into it, fills header metadata, and hands it to hypfs_dbfs.c for one-shot reading.

## Dependencies
It depends on asm DIAG 204 interfaces, vmalloc and vzalloc helpers, EBCDIC support headers, debugfs file registration through hypfs_dbfs.c, and optional filesystem init through hypfs_diag_fs_init from hypfs_diag.h.

## Integration Points
hypfs_dbfs_init calls hypfs_diag_init as part of overall hypfs bring-up. When the detected format is extended, this file registers the diag_204 debugfs file; it also chains into optional filesystem support so the same data source can back both debugfs and the real hypfs filesystem.

## Risks
Probe logic is hardware-sensitive and has to manage multiple subcodes, format sizes, and allocation strategies. If probe state or buffer lifetimes are mishandled, users can get stale, truncated, or unsupported hypervisor data, and the retry loop on EBUSY must remain interruptible to avoid stuck readers.

## Test/Build Signals
Initialization logs indicate whether the hardware supports hypfs and whether the filesystem layer could also start. Runtime signals include successful reads of the diag_204 debugfs file and correct selection between simple and extended DIAG 204 formats.
