# Research: sources/linux/drivers/media/platform/nxp/imx8-isi/imx8-isi-debug.c

## Purpose

`imx8-isi-debug.c` adds debugfs register-dump support for the i.MX8 ISI driver. When debugfs is enabled, it creates one read-only file per ISI pipe that prints selected channel registers, including extended DMA address registers on platforms with 36-bit DMA support.

## Important APIs/Data Structures

- `mxc_isi_debug_dump_regs_show()` is the seq_file show callback.
- `DEFINE_SHOW_ATTRIBUTE(mxc_isi_debug_dump_regs)` creates the file operations for the read-only debugfs files.
- `struct debug_regs` is a local offset/name pair used to build register dump tables.
- `registers[]` lists common channel registers, and `registers_36bit_dma[]` lists the upper-address registers used only on 36-bit DMA platforms.
- `mxc_isi_debug_init()` and `mxc_isi_debug_cleanup()` are the public hooks called by core probe/remove when `CONFIG_DEBUG_FS` is enabled.

## Control Flow

Debug init creates a root directory named after the device and then creates `pipeN` files for every hardware channel. Reading a file calls the show callback with the pipe as private data. The show callback uses `pm_runtime_get_if_in_use()` to avoid waking a suspended device solely for debugging; if the device is active, it prints the pipe ID, reads all common registers, optionally reads 36-bit DMA registers, and drops the runtime PM reference. Cleanup removes the debugfs tree recursively.

## Dependencies

- Linux debugfs, seq_file, IO, device, and runtime PM APIs.
- Shared ISI types from `imx8-isi-core.h`.
- Register offsets from `imx8-isi-regs.h`.
- This file is compiled only when `CONFIG_DEBUG_FS` is enabled by the Makefile.

## Integration Points

- Core probe calls `mxc_isi_debug_init(isi)` after V4L2 setup.
- Core remove calls `mxc_isi_debug_cleanup(isi)` before other cleanup.
- The shared header supplies inline no-op replacements when debugfs is disabled.
- Register selection mirrors hardware configuration performed in `imx8-isi-hw.c`.

## Risks

- `sprintf(name, "pipe%u", pipe->id)` uses an 8-byte buffer; current pipe IDs are small, but the bound is implicit.
- Debug reads skip output when runtime PM says the device is inactive, which is safe but can surprise users expecting a register dump.
- The dump has no locking around concurrent hardware programming; values are snapshots and may be inconsistent during active streaming.
- New registers added to hardware programming paths may not be reflected in the debug dump.

## Test/Build Signals

- With `CONFIG_DEBUG_FS=y`, the file should compile into `imx8-isi.o`; with it disabled, header stubs should remove references.
- Runtime validation should check that `/sys/kernel/debug/<dev>/pipeN` files appear, do not wake suspended hardware, and print extended address registers on `has_36bit_dma` platforms.
