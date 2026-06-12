# Research: sources/linux/drivers/firmware/tegra/bpmp-debugfs.c

## Purpose
This file mirrors BPMP firmware debug entries into Linux debugfs. It supports both an in-band `MRQ_DEBUG` protocol and a shared-memory `MRQ_DEBUGFS` protocol, creating local debugfs files/directories that proxy reads and writes to BPMP firmware.

## Important APIs and Data Structures
`struct seqbuf` is a small parser for firmware directory listings. `bpmp_debug_fops` handles in-band file operations through `MRQ_DEBUG`. `debugfs_fops` handles shared-memory file operations through `MRQ_DEBUGFS`. Key helpers include `get_filename()`, `mrq_debug_open/read/write/close()`, `bpmp_populate_debugfs_inband()`, `mrq_debugfs_read/write/dumpdir()`, `bpmp_populate_dir()`, `bpmp_populate_debugfs_shmem()`, and `tegra_bpmp_init_debugfs()`.

## Control Flow
Initialization tests firmware support for `MRQ_DEBUG` first and falls back to `MRQ_DEBUGFS`. It creates `/sys/kernel/debug/bpmp/debug` and recursively populates entries from firmware-provided directory metadata. File reads resolve the local debugfs path back to a BPMP path, issue the appropriate MRQ, and stream the returned data to seq_file. File writes copy user data into kernel or DMA-coherent buffers and send it to firmware.

## Dependencies
The code depends on debugfs, DMA coherent allocations for the shared-memory protocol, BPMP MRQ transfer APIs from `bpmp.c`, BPMP ABI structures, userspace copy helpers, and a global mutex `bpmp_debug_lock` that serializes firmware debug file operations.

## Integration Points
`tegra_bpmp_probe()` calls `tegra_bpmp_init_debugfs()` after BPMP firmware is reachable. The mirrored files expose firmware-defined diagnostics and controls to developers without hard-coding every file in the kernel driver.

## Risks
Firmware-provided directory data is parsed recursively and must be validated for overflow, malformed depth, oversized names, and buffer limits. `get_filename()` depends on debugfs path relationships and fixed-size path buffers. Shared-memory MRQs cast DMA addresses to 32-bit fields, so allocations use `GFP_DMA32`. Error handling removes the root on initialization failure but runtime file errors are surfaced per operation.

## Test and Build Signals
Build requires `CONFIG_DEBUG_FS`. Runtime signals include creation of the `bpmp/debug` tree, successful directory population through either protocol, readable firmware files, writable files respecting firmware lengths, and clean failure when firmware returns malformed directory listings or unsupported MRQs.
