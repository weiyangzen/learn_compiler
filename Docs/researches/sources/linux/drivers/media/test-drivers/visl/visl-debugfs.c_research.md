# Research: sources/linux/drivers/media/test-drivers/visl/visl-debugfs.c

## Purpose
`visl-debugfs.c` implements optional debugfs support for dumping raw OUTPUT bitstream buffers during selected VISL frames. It creates a `visl/bitstream` debugfs directory, stores one debugfs blob per traced OUTPUT buffer, and clears the blobs on streamoff or device cleanup unless retention is requested by module parameter.

## Important APIs/Data Structures
The main data structure is `struct visl_blob`, which links a debugfs dentry with a `struct debugfs_blob_wrapper` and list node. The per-device state used here is `debugfs_root`, `bitstream_debugfs`, `bitstream_blobs`, and `bitstream_lock` in `struct visl_dev`.

Important functions are `visl_debugfs_init()`, `visl_debugfs_bitstream_init()`, `visl_trace_bitstream()`, `visl_debugfs_clear_bitstream()`, `visl_debugfs_bitstream_deinit()`, and `visl_debugfs_deinit()`.

## Control Flow
Initialization creates the top-level `visl` directory, initializes the blob list and mutex, then creates the `bitstream` subdirectory. When decoder execution asks to trace a frame, `visl_trace_bitstream()` maps the OUTPUT vb2 plane, allocates a `visl_blob`, copies the plane payload into `vzalloc()` memory, creates a read-only debugfs blob named from the source sequence number, and appends it to the device list under lock.

Cleanup walks the blob list under `bitstream_lock`, removes each debugfs entry, frees the copied buffer with `vfree()`, and frees the blob wrapper. Deinit clears current blobs, recursively removes the debugfs directories, and nulls the dentry pointers.

## Dependencies
The file depends on debugfs, list handling, mutexes, V4L2 mem2mem/vb2 buffer helpers, and local VISL context/run structures. It is compiled only when the Kconfig path enables `CONFIG_VISL_DEBUGFS`; otherwise the header supplies inline stubs.

## Integration Points
`visl_probe()` calls `visl_debugfs_init()`. `visl_device_run()` calls `visl_trace_bitstream()` when the current frame sequence is inside the configured trace window. `visl_stop_streaming()` calls `visl_debugfs_clear_bitstream()` unless `keep_bitstream_buffers` is set. Device release calls `visl_debugfs_deinit()`.

## Risks
The copied payload size comes from the vb2 payload, so incorrect userspace payload accounting can amplify memory consumption. Debugfs creation failure after allocation must free both blob memory and wrapper, which this file handles. The trace names are based on source sequence; sequence reuse after stream restart can collide if old blobs are retained.

## Test/Build Signals
Build signals include successful compilation with `CONFIG_VISL_DEBUGFS=y` or module-enabled VISL debugfs. Runtime signals include `/sys/kernel/debug/visl/bitstream` appearing, `bitstreamN` files appearing only for the configured frame range, and files being removed on streamoff unless `keep_bitstream_buffers` is enabled.
