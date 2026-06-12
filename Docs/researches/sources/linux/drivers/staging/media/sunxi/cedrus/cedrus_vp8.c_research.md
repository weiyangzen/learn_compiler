# Research: sources/linux/drivers/staging/media/sunxi/cedrus/cedrus_vp8.c

## Purpose
This file implements Cedrus VP8 stateless decode support using the H.264/VP8 shared hardware block. It manages entropy probability buffers, VP8 header side parsing required by hardware, reference addresses, segmentation/filter registers, interrupts, and codec callbacks.

## Important APIs/Data Structures
The exported `cedrus_dec_ops_vp8` supplies `irq_clear`, `irq_disable`, `irq_status`, `setup`, `start`, `stop`, and `trigger`. Important local data includes `prob_table_init`, `k_mv_entropy_update_probs`, the per-context `entropy_probs_buf`, and helper routines for hardware bit reads and VP8 probability updates.

## Control Flow
Start allocates and initializes the entropy probability buffer. Setup enables the H.264/VP8 engine, programs bitstream addresses, output/reference luma/chroma addresses, frame size and VP8 PPS/QP/filter/segmentation registers, performs required header reads via hardware bit triggers, updates probabilities when requested, and enables interrupts. Trigger writes `VE_H264_TRIGGER_TYPE_VP8_SLICE_DECODE`. Stop frees the entropy buffer.

## Dependencies
It depends on V4L2 VP8 stateless frame controls, vb2 DMA-contig buffers, Cedrus H.264/VP8 shared register definitions, and V4L2 reference timestamps.

## Integration Points
`cedrus_video.c` selects `cedrus_dec_ops_vp8` for `V4L2_PIX_FMT_VP8_FRAME`; `cedrus_dec.c` supplies `run->vp8.frame_params`. The hardware engine mode in `cedrus_hw.c` maps VP8 to the H.264 decode mode bit.

## Risks
The file comments state that extra hardware bitstream parsing is unexpectedly necessary, so correctness depends on hardware side effects not obvious from V4L2 controls. Probability-buffer contents and update logic are large and easy to regress. Reference timestamps must resolve to valid capture buffers for inter frames.

## Test/Build Signals
Build requires VP8 stateless control definitions. Runtime signals include key and inter frames completing, probability refresh/update behavior across frames, no VLD/decode error interrupts, and no watchdog timeout.
