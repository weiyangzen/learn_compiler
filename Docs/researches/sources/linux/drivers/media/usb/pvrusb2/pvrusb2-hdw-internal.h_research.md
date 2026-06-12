# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-hdw-internal.h

## Purpose

`pvrusb2-hdw-internal.h` is the private hardware-core contract for the pvrusb2 driver. It extends the public hardware API with implementation-only state, control descriptors, lock helpers, USB endpoint constants, I2C dispatch hooks, firmware state constants, analog/digital pathway state, and the complete `struct pvr2_hdw` definition used by the hardware implementation and closely related modules.

## Important APIs and Data Structures

The file defines `struct pvr2_ctl_info`, the metadata and callback table behind each driver control. It includes value accessors, dirty tracking, symbolic conversion hooks, optional V4L control IDs, internal IDs, default values, and type-specific integer, enum, or bitmask metadata.

`struct pvr2_ctrl` is the per-control handle exposed through the public control layer. It binds one `pvr2_ctl_info` descriptor to the owning `struct pvr2_hdw`.

`struct pvr2_hdw` is the central hardware state object. Key fields include USB and V4L2 handles, workqueue state, video stream pointer, `big_lock` and `ctl_lock`, unit/device identity strings, I2C adapter and address dispatch table, IR setup data, low-level command URBs and buffers, firmware retrieval buffers, tuner/frequency state, standard masks, control values and dirty flags, cx2341x encoder control state, input masks, stream type state, timers, waitqueue, and the state-machine bits that roll up into `master_state`.

Private constants include FX2/video endpoint identifiers, `PVR2_CTL_BUFFSIZE`, `FREQTABLE_SIZE`, firmware loading states, pathway states, and `PVR2_I2C_FUNC_CNT`. The `LOCK_TAKE` and `LOCK_GIVE` macros pair kernel mutex operations with debug held flags.

## Control Flow

This header does not implement runtime control flow, but it determines how the implementation coordinates work. `pvrusb2-hdw.c` uses the state bits to evaluate pipeline transitions, timers to defer decoder and encoder operations, `workpoll` to schedule state evaluation, and the command URB fields to serialize low-level FX2 requests through `ctl_lock`.

The control table flow is also shaped here: each control operation is indirected through function pointers in `pvr2_ctl_info`, while actual values and dirty flags live in `struct pvr2_hdw`.

## Dependencies

The header depends on kernel V4L2, I2C, workqueue, and mutex headers, plus `pvrusb2-hdw.h`, `pvrusb2-io.h`, `pvrusb2-devattr.h`, `cx2341x`, and IR I2C media definitions. It is intentionally private and should only be included by implementation files that need direct access to hardware internals.

## Integration Points

`pvrusb2-hdw.c` is the primary consumer and fills nearly every field. `pvrusb2-i2c-core.c` uses the I2C adapter, algorithm, dispatch table, IR data, command buffer, and lock macros. Encoder, audio, video, and EEPROM helpers can use this private structure to coordinate with the core hardware layer.

The public interfaces in `pvrusb2-hdw.h` hide this structure from V4L, sysfs, and other external layers, preserving a narrower integration boundary.

## Risks

The large `struct pvr2_hdw` mixes lifecycle, command transport, stream, V4L2, I2C, control, timer, and debug state, so field invariants are implicit and easy to violate. Locking correctness depends on callers using the right lock before touching shared state or low-level command buffers. The `LOCK_TAKE` macros track held state for debugging, but they do not enforce ownership beyond the mutex itself.

State bits such as `state_pipeline_pause`, `state_decoder_quiescent`, and `state_encoder_runok` are tightly coupled with timers and workqueue scheduling. Adding fields or users without understanding those dependencies can cause stalled streaming, premature hardware access, or missed wakeups.

## Test and Build Signals

Build coverage should catch missing private dependencies, type mismatches, and changed media API signatures. Runtime signals are mostly driver traces: lock-held flags appear in debug info, state bits appear in state reports, and command debug fields help diagnose control-transfer hangs. Because this is a header-only internal contract, meaningful validation comes from compiling the pvrusb2 driver and exercising probe, initialization, I2C, sysfs control access, and streaming transitions.
