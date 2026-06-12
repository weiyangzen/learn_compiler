# Research: sources/linux/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_fw_vpu.c

## Purpose
Implements the legacy VPU firmware backend for the MediaTek vcodec firmware abstraction, including VPU watchdog reset handlers for decoder and encoder contexts.

## Important APIs/Data Structures
Backend operations cover firmware load, decoder/encoder capability queries, DM address mapping, IPI registration/send, and release. Public initializer is `mtk_vcodec_fw_vpu_init`. Reset handlers are `mtk_vcodec_vpu_reset_dec_handler` and `mtk_vcodec_vpu_reset_enc_handler`.

## Control Flow
Initializer finds the VPU platform device from the vcodec platform device, registers a watchdog reset handler using decoder or encoder reset ID, allocates and fills `struct mtk_vcodec_fw`, and returns it. Watchdog handlers mark every active context in the device context list as `MTK_STATE_ABORT` under the context-list spinlock.

## Dependencies
Includes decoder and encoder private headers and firmware private definitions. Uses the MediaTek VPU API for firmware load, capability query, DM mapping, IPI registration/send, watchdog registration, and platform-device acquisition.

## Integration Points
Selected by `mtk_vcodec_fw_select` when devicetree uses the VPU firmware provider. Decoder open loads firmware and reads capabilities through the common wrapper. Reset handlers integrate with context state so later QBUF/DQBUF paths fail cleanly.

## Risks
The VPU backend ignores the common `wait` argument in IPI send. Watchdog reset marks all contexts aborted, so a firmware reset is a device-wide failure. `vpu_get_plat_device` failure returns `-EINVAL`, while allocation failure must put the VPU device reference.

## Test/Build Signals
Runtime signals include firmware device discovery, successful `vpu_load_firmware`, capability bits, IPI registration, and context state transition to abort after watchdog timeout.
