# Research: sources/linux/drivers/media/platform/chips-media/coda/coda.h

## Purpose

`coda.h` is the shared internal interface for the CODA V4L2 driver. It defines product IDs, per-device and per-context state, codec descriptors, queue data, parameter/control storage, auxiliary DMA buffers, IRAM bookkeeping, context operation callbacks, tiled-map constants, debug helpers, and function prototypes shared by the CODA BIT, common, GDI, H.264, JPEG, MPEG-2, and MPEG-4 files.

## Important APIs/Data Structures

- `enum coda_product` identifies supported hardware generations: CODA_DX6, CODA_HX4, CODA_7541, and CODA_960.
- `struct coda_devtype` describes immutable per-platform capabilities: firmware fallback names, product, codec table, video devices, and required work/temp/IRAM sizes.
- `struct coda_dev` is the per-platform-device object containing V4L2/video-device state, clocks, reset, register base, firmware and auxiliary buffers, IRAM pool/allocation, mutexes, ordered workqueue, mem2mem device, ID allocator, debugfs root, and macroblock-error ratelimit state.
- `struct coda_codec` describes one conversion pair with codec mode, source/destination fourcc, and max dimensions.
- `struct coda_params` is the main control/codec parameter store: rotation, H.264/MPEG-2/MPEG-4 profile/level/QP/deblocking/slice/rate settings, JPEG quality/restart/tables, codec modes, frame-rate/bitrate/VBV, force-I flags, and change flags.
- `struct coda_q_data` stores per-queue width, height, stride, size, fourcc, and active rectangle.
- `struct coda_buffer_meta` preserves source-buffer sequence/time metadata and bitstream FIFO offsets for decoder output matching.
- `struct coda_iram_info` records per-run IRAM allocations and AXI SRAM enable bits.
- `struct coda_context_ops` abstracts encoder/decoder/direct-JPEG behavior behind queue init, reqbufs, start, prepare/finish run, timeout, sequence init/end work, and release callbacks.
- `struct coda_ctx` stores all per-file-instance state: locks/work/completion, selected video device and ops, streaming flags, sequences, queues, controls, VPU headers, bitstream FIFO, aux buffers, internal frames, metadata list, IRAM, tiling/VDOA flags, firmware register shadow values, and EOS wakeup serialization.

## Control Flow

The header itself has no executable flow beyond inline helpers, but it defines the contracts used by the implementation files. `get_q_data()` maps V4L2 buffer type to the source or destination queue slot. `coda_get_bitstream_payload()` returns the current FIFO fill. The inline `coda_bitstream_can_fetch_past()` compares FIFO write index with an aligned target plus the CODA decoder prefetch margin; the public prototype also exists because non-inline use is expected by older builds or external compilation units.

Function prototypes establish the cross-file call graph: register access and DMA base writing from `coda-common.c`; queue init and auxiliary buffers from the common layer; BIT reset/bitstream/EOS and IRQ from `coda-bit.c`; GDI setup from `coda-gdi.c`; H.264/JPEG/MPEG-2/MPEG-4 helpers from their codec files; direct JPEG ops and IRQ from `coda-jpeg.c`; and context ops exported by BIT/JPEG implementations.

## Dependencies

The header includes Linux debugfs, ID allocator, IRQ, mutex, kfifo, videodev2, ratelimit, V4L2 controls/device/file-handle, videobuf2 V4L2, and `coda_regs.h`. It forward-declares `struct coda_video_device`, `struct coda_huff_tab`, `struct coda_ctx`, and VDOA-related pointers used by implementation files.

## Integration Points

All listed CODA source files include this header and use its structures as their shared ABI. `coda-common.c` owns allocation and initialization of `struct coda_dev` and `struct coda_ctx`; `coda-bit.c` and `coda-jpeg.c` implement the `struct coda_context_ops` callbacks stored in the context; codec helper files read or update `ctx->params`; `coda-gdi.c` consumes `ctx->tiled_map_type`; and IRQ handlers complete `ctx->completion`.

## Risks

- `struct coda_ctx` mixes scheduler state, hardware register shadows, bitstream FIFO state, codec parameters, and buffer metadata; layout or lifecycle changes have broad cross-file effects.
- Many fields are protected by different locks (`dev_mutex`, `coda_mutex`, `buffer_mutex`, `bitstream_mutex`, `buffer_meta_lock`, and `wakeup_mutex`). Callers must preserve the locking assumptions documented in implementation code.
- The inline bitstream prefetch logic assumes a 256-byte period and 512-byte margin; changing it affects decoder scheduler readiness and deadlock avoidance.
- Static table sizes such as `CODA_MAX_FRAMEBUFFERS` and `FMO_SLICE_SAVE_BUF_SIZE` are embedded in allocation and hardware programming logic.

## Test/Build Signals

The main build signal is that all CODA implementation files compile against this shared header without incomplete types, duplicate prototypes, or mismatched callback signatures. Runtime validation is indirect: successful context open/release, queue setup, controls, BIT/direct JPEG runs, IRQ completion, EOS signaling, and debugfs buffer exposure all depend on the data contracts defined here.
