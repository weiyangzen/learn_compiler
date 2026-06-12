# Research: sources/linux/drivers/staging/media/sunxi/cedrus/cedrus.h

## Purpose
This is the central Cedrus internal header. It defines capability bits, per-codec run metadata, per-buffer side-buffer state, per-file context state, codec operation callbacks, platform variant data, device state, and low-level register/DMA helper inlines.

## Important APIs/Data Structures
- `CEDRUS_CAPABILITY_*` flags gate codecs, untiled formats, and H.265 10-bit support.
- `struct cedrus_run` carries the current source/destination buffers plus codec-specific V4L2 control pointers.
- `struct cedrus_buffer` extends vb2 buffers with H.264/H.265 motion-vector column buffer state.
- `struct cedrus_ctx` holds formats, current codec ops, bit depth, controls, and codec side buffers.
- `struct cedrus_dec_ops` defines codec callbacks for IRQ, setup, start/stop, trigger, and extra capture size.
- Inline helpers wrap register I/O, polling, DMA address calculation, reference-buffer writes, and type conversions.

## Control Flow
There is no standalone execution, but the structures shape all Cedrus paths: open creates `cedrus_ctx`, queueing creates `cedrus_buffer`, `cedrus_device_run()` fills `cedrus_run`, and hardware/codec files call helpers to program registers and buffer addresses.

## Dependencies
It depends on V4L2 controls/device/mem2mem, vb2 V4L2 and DMA-contig APIs, platform device support, workqueues, and polling helpers. It forward-declares external codec ops implemented in separate files.

## Integration Points
Every Cedrus implementation file includes this header. It is the ABI between generic V4L2/mem2mem code, hardware code, and codec-specific register setup.

## Risks
Incorrect DMA address helpers affect every codec and output format. `cedrus_write_ref_buf_addr()` writes zero if `vb2_find_buffer()` fails, which can hide missing references until decode artifacts or hardware errors. Any change to `struct cedrus_buffer` side-buffer lifetime must remain aligned with codec `start()`/`stop()` cleanup.

## Test/Build Signals
Successful module build confirms all struct members and extern declarations match implementation users. Runtime validation includes codec switching by output format, reference-buffer lookup correctness, and register writes under all capture pixel formats.
