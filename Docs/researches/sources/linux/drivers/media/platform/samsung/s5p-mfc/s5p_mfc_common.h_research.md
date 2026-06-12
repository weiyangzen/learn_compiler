# Research: sources/linux/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_common.h

## Purpose
`s5p_mfc_common.h` is the central type and macro contract for the Samsung MFC driver. It defines device/context state, queue state, codec IDs, command response IDs, DMA buffer representations, hardware variant metadata, encoding parameter containers, V4L2 format/control descriptors, helper macros, and core function prototypes shared across the driver.

## Important APIs/Data Structures
The key data structures are `struct s5p_mfc_dev` for global device state, `struct s5p_mfc_ctx` for per-open V4L2 codec instances, `struct s5p_mfc_buf` for queued vb2 buffers and DMA addresses, `struct s5p_mfc_pm` for clocks, `struct s5p_mfc_variant` and `struct s5p_mfc_buf_size` for SoC-specific sizing, `struct s5p_mfc_codec_ops` for codec frontend hooks, `struct s5p_mfc_fmt` for pixel/codec formats, and `struct mfc_control` for control setup. Important enums include `s5p_mfc_inst_state`, `s5p_mfc_queue_state`, `s5p_mfc_inst_type`, and `s5p_mfc_decode_arg`. Important macros include `mfc_read`, `mfc_write`, `s5p_mfc_hw_call`, `call_cop`, `file_to_ctx`, `ctrl_to_ctx`, version checks, and version-bit masks.

## Control Flow
This header does not implement driver control flow beyond inline/helper macros. It defines the state machine values consumed by open/close, decode, encode, IRQ, suspend/resume, and command paths. `s5p_mfc_hw_call()` is a central dispatch mechanism that calls version-selected operation tables and returns `-ENODEV` when a callback is unavailable.

## Dependencies
It depends on Linux platform-device, V4L2, v4l2-ctrls, v4l2-device, v4l2-ioctl, videobuf2-v4l2, videobuf2-dma-contig, and the MFC register headers. It directly includes `regs-mfc.h` and `regs-mfc-v12.h`, which pulls in the whole register-generation chain.

## Integration Points
Every listed MFC C file includes or depends on this header. `s5p_mfc.c` owns `struct s5p_mfc_dev` lifecycle; `s5p_mfc_dec.c` manipulates `struct s5p_mfc_ctx` queues/formats/controls; `s5p_mfc_ctrl.c` uses firmware and private-buffer fields; command backends use codec modes and context buffer data; operation backends use register and DMA fields.

## Risks
This is a high-blast-radius header: field layout changes affect all driver objects. The visible text includes an extra `};` after `struct s5p_mfc_buf_size_v6`, which would be a syntax error if present in the compiled tree. The `s5p_mfc_hw_call` macro evaluates `f->op(args)` inside `typeof`, so callback signatures must remain consistent. State-machine misuse can leave buffers queued, clocks on, or hardware locked.

## Test/Build Signals
Build signals are immediate because almost every MFC translation unit includes this header. Runtime signals include stable context open/close, correct V4L2 queue operation, correct version dispatch, no `-ENODEV` from missing callbacks in active paths, and no IRQ/watchdog stalls caused by inconsistent state or queue counters.
