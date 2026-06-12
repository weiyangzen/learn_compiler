# Research: sources/linux/arch/arm64/include/asm/stacktrace/frame.h

## Purpose
This header defines the arm64 frame-record formats and metadata record types understood by the unwinder.

## Important APIs/data structures
It exports `FRAME_META_TYPE_NONE`, `FRAME_META_TYPE_FINAL`, and `FRAME_META_TYPE_PT_REGS`, plus `struct frame_record` and `struct frame_record_meta`.

## Control flow
There is no executable control flow, but the comments describe semantic control in the unwinder: final records terminate successfully, pt_regs metadata tells the unwinder to consume trap-frame PC/LR values specially, and all other metadata values are reserved and should be treated as errors.

## Dependencies
It depends only on standard integer types when included from C.

## Integration points
`struct pt_regs` embeds `struct frame_record_meta`, and the common stack unwinder consumes `struct frame_record` objects according to these semantics. `asm/processor.h` startup helpers explicitly verify that a new task begins with a final-frame metadata state.

## Risks
This is an ABI between assembly frame construction, trap-frame layout, and unwinder logic. Reserved metadata values must remain invalid unless the unwinder grows support for them.

## Test/build signals
Validation comes from correct stack unwinding across normal frames and `pt_regs` frames. There are no internal assertions in the header itself.
