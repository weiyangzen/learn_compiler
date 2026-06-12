# Research: sources/linux/lib/xz/xz_dec_test.c

## Purpose
`xz_dec_test.c` implements a diagnostic character-device module that feeds user-provided `.xz` data into the in-kernel XZ decoder and logs decoder status plus CRC32 of decompressed output.

## Important APIs and Data Structures
- Device constants: `DICT_MAX` sets a 1 MiB dictionary limit and `DEVICE_NAME` is `xz_dec_test`.
- Module state: `device_major`, `device_is_open`, decoder `state`, last decoder `ret`, input/output buffers, `struct xz_buf buffers`, and output CRC accumulator.
- File operations: `xz_dec_test_open()`, `xz_dec_test_release()`, and `xz_dec_test_write()`.
- Module lifecycle: `xz_dec_test_init()` and `xz_dec_test_exit()`.

## Control Flow
Module init allocates an XZ decoder in `XZ_PREALLOC` mode and registers a dynamic character-device major. Opening the device enforces single-user access, resets decoder state, clears buffer positions, and initializes CRC. Writes copy chunks from userspace into `buffer_in`, call `xz_dec_run()` until input is consumed, output is drained, or an end/error status appears, and update CRC over produced output. On `XZ_STREAM_END`, it logs the final CRC and returns the number of bytes consumed; further bytes are reported as garbage.

## Dependencies
The file depends on module, filesystem, user-copy, kernel logging, CRC32, and public XZ headers. It calls `xz_dec_init()`, `xz_dec_reset()`, `xz_dec_run()`, and `xz_dec_end()`.

## Integration Points
This module is enabled by `CONFIG_XZ_DEC_TEST` and is meant for decoder development. Users create a character device with the logged major number and write `.xz` streams to it. It validates decoder behavior without storing decompressed output.

## Risks
- The device is intentionally single-open and uses global state; concurrent users are rejected rather than isolated.
- It accepts only one XZ stream with no stream padding; bytes after the first stream are treated as garbage.
- It is a development/test interface and should not be enabled in production kernels unless needed.
- CRC logging verifies output content externally but does not return decompressed bytes to userspace.

## Test/Build Signals
- Build should cover `CONFIG_XZ_DEC_TEST=m` and built-in forms with `CONFIG_XZ_DEC` enabled.
- Runtime tests should write valid streams, truncated streams, corrupt streams, streams exceeding the 1 MiB dictionary limit, and trailing-garbage inputs, then verify logged XZ status and CRC32.
