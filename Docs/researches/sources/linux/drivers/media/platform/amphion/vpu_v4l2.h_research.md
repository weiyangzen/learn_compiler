# Research: sources/linux/drivers/media/platform/amphion/vpu_v4l2.h

## Purpose
`vpu_v4l2.h` declares the common Amphion V4L2 helper API used by encoder, decoder, message, and firmware glue code. It is the shared interface for instance locking, buffer metadata, format negotiation, queue processing, EOS/source-change notifications, and vb2 DMA address extraction.

## Important APIs/Data Structures
- Instance synchronization: `vpu_inst_lock()` and `vpu_inst_unlock()`.
- Buffer metadata helpers: `vpu_set_buffer_state()`, `vpu_get_buffer_state()`, and `vpu_set_buffer_average_qp()`.
- File lifetime: `vpu_v4l2_open()` and `vpu_v4l2_close()`.
- Format and buffer sizing: `vpu_get_fmt_plane_size()` and `vpu_try_fmt_common()`.
- Queue traversal and lookup: `vpu_next_src_buf()`, `vpu_find_buf_by_sequence()`, `vpu_find_buf_by_idx()`, `vpu_get_num_buffers()`, and `vpu_is_source_empty()`.
- `vpu_get_format()` maps a V4L2 queue type to `inst->out_format` or `inst->cap_format`.

## Control Flow
Callers use the declarations to work with the generic V4L2 layer without including the implementation file. Encoder/decoder fops typically call open/close helpers, ioctl handlers call format helpers, and codec/message paths call process and lookup helpers after firmware events. `vpu_get_format()` is an inline branch on `V4L2_TYPE_IS_OUTPUT()`, ensuring the output and capture formats are selected consistently across the driver.

## Dependencies
The header includes `<linux/videodev2.h>` and relies on surrounding Amphion headers to define `struct vpu_inst`, `struct vpu_format`, and `struct vb2_v4l2_buffer`. It also relies on videobuf2 and V4L2 types from transitive includes in users.

## Integration Points
- Used by `vpu_v4l2.c` implementation and Amphion encoder/decoder files.
- Used by firmware backends such as Windsor to convert `vb2_buffer` planes to DMA addresses via `vpu_get_vb_phy_addr()`.
- Connects V4L2 queue state to codec session operations through `vpu_process_output_buffer()` and `vpu_process_capture_buffer()`.

## Risks
- The header assumes consumers include the right Amphion core definitions before or alongside it; standalone include order may fail if `struct vpu_inst` is incomplete for inline field access.
- `vpu_get_format()` treats every non-output type as capture; misuse with metadata or unsupported queue types would return capture format silently.
- The buffer lookup APIs expose sequence and index based retrieval, so callers need to handle missing buffers and stale sequence numbers.

## Test/Build Signals
No build was run for this report. Include-order tests and a normal Amphion driver compile are the primary signals. Runtime coverage should confirm output/capture format selection, DMA address extraction with data offsets, source-empty detection, and EOS/source-change notification paths.
