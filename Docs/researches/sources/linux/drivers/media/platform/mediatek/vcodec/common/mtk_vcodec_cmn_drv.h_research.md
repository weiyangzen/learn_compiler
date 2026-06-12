# Research: sources/linux/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_cmn_drv.h

## Purpose
Provides common MediaTek vcodec data types shared between decoder and encoder sides: queue identifiers, register-base indices, clock/PM containers, decoder hardware IDs, instance states, format types, format descriptors, queue data, and instance type.

## Important APIs/Data Structures
Key constants are `MTK_VCODEC_MAX_PLANES` and `WAIT_INTR_TIMEOUT_MS`. Important enums are `mtk_q_type`, `mtk_hw_reg_idx`, `mtk_vdec_hw_id`, `mtk_instance_state`, `mtk_fmt_type`, and `mtk_instance_type`. Important structs are `mtk_vcodec_clk_info`, `mtk_vcodec_clk`, `mtk_vcodec_pm`, `mtk_video_fmt`, and `mtk_q_data`.

## Control Flow
The header has no runtime flow, but its states drive both V4L2 queue behavior and hardware wait paths. Decoder contexts transition through `MTK_STATE_FREE`, `INIT`, `HEADER`, `FLUSH`, and `ABORT`; queue data tells ioctl and vb2 handlers how many planes and bytes each buffer needs.

## Dependencies
Includes Linux platform and V4L2/vb2/mem2mem headers. It is included by decoder and encoder driver-private headers.

## Integration Points
The decoder driver embeds `mtk_q_data` per source/destination queue, stores PM data in device and child hardware structures, and uses register indices for `reg_base[]`. Common utilities use `mtk_instance_type` to distinguish decoder from encoder context pointers.

## Risks
Register index order is shared across many helpers; shifting values can break register mapping. `MTK_VCODEC_MAX_PLANES` bounds queue arrays and must stay compatible with supported formats. The first field of decoder/encoder contexts is assumed by some common helpers that inspect instance type through a generic pointer.

## Test/Build Signals
Build coverage comes from both decoder and encoder. Runtime signals include correct queue setup sizes, valid register-base lookups, and state transitions that prevent queueing after `MTK_STATE_ABORT`.
