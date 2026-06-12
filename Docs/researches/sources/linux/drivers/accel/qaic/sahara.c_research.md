# Research: sources/linux/drivers/accel/qaic/sahara.c

## Purpose
Implements the QAIC Sahara boot/download protocol on the `QAIC_SAHARA` MHI channel. It serves firmware image fragments to the device during boot and can also pull device memory dumps into a structured devcoredump when the device enters memory-debug mode.

## Important APIs/Data Structures
`struct sahara_packet` models the protocol commands. `struct sahara_context` stores channel buffers, active firmware image state, memory-dump reconstruction state, and work items. `aic100_image_table[]` and `aic200_image_table[]` map device image IDs to firmware paths. Public entry points are `sahara_register()` and `sahara_unregister()`.

## Control Flow
MHI probe allocates RX/TX buffers, picks the firmware image table based on the controller name, prepares the channel, and posts one receive buffer. `sahara_processing()` dispatches incoming commands: `HELLO` replies with version/mode acceptance, `READ_DATA` locates and serves the requested firmware bytes, `END_OF_IMAGE` releases the active firmware and may send `DONE`, and `MEM_DEBUG64` switches into dump mode. Dump mode flips the protocol direction: the host sends `MEM_READ64` requests for the dump table and then each image range, while `sahara_dump_processing()` reconstructs a metadata header, normalized table, and contiguous payload buffer before publishing a devcoredump.

## Dependencies
Uses MHI, firmware loading APIs, devcoredump, vmalloc, workqueues, overflow helpers, and string helpers. It is independent from the normal QAIC DRM/control path and does not include `qaic.h`.

## Integration Points
Registered from `qaic_drv.c` at module init so the boot ROM / early firmware can fetch images before the normal QAIC control channel is usable. The devcoredump output complements the SSR crashdump flow in `qaic_ssr.c` but is protocol-separate.

## Risks
The protocol is stateful and device-driven; wrong image IDs, malformed offsets, or unsupported dump table lengths cause resets rather than recovery. The implementation supports both non-streaming AIC100 and streaming AIC200 read-data semantics, so buffer allocation and MHI flag usage differ by family. Dump reconstruction trusts table sizes enough to allocate potentially large vmalloc regions after overflow checks.

## Test/Build Signals
Runtime signals are successful firmware requests for known image IDs, proper boot progression after `HELLO`/`READ_DATA`, and creation of a devcoredump in memory-debug mode. Build success also depends on firmware, MHI, and devcoredump kernel support.
