# Research: sources/linux/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_intr.h

## Purpose
Declares the common interrupt wait API and interrupt-received marker for MediaTek vcodec decoder/encoder paths.

## Important APIs/Data Structures
`MTK_INST_IRQ_RECEIVED` is the reason flag used by IRQ handlers. `mtk_vcodec_wait_for_done_ctx` is declared with timeout in milliseconds and hardware index.

## Control Flow
The header defines the handshake convention: hardware-specific IRQ handlers set an interrupt type such as `MTK_INST_IRQ_RECEIVED`, wake a context waitqueue, and command code waits through the common helper.

## Dependencies
Forward-declares decoder and encoder context structures. It relies on implementation-side inclusion for waitqueue and platform details.

## Integration Points
Included by decoder main driver, child hardware driver, and common interrupt implementation. It connects IRQ handlers in decoder files to lower-level codec command paths.

## Risks
Only one generic reason flag is declared here; more detailed hardware statuses are stored elsewhere. Users must pass a valid `hw_id` matching context waitqueue arrays.

## Test/Build Signals
Build signal is consistent declaration with `mtk_vcodec_intr.c`. Runtime signal is IRQ handlers waking waiters with `MTK_INST_IRQ_RECEIVED` and avoiding command timeout logs.
