# Research: sources/linux/include/linux/firmware/mediatek/mtk-adsp-ipc.h

## Purpose
This header defines MediaTek ADSP IPC mailbox helpers for request/response messaging with audio DSP firmware.

## Important APIs/Data Structures
It defines mailbox command IDs `MTK_ADSP_IPC_REQ`, `MTK_ADSP_IPC_RSP`, operation flags, `struct mtk_adsp_ipc`, `struct mtk_adsp_ipc_ops` with an RX callback, and `struct mtk_adsp_chan`. APIs include `mtk_adsp_ipc_set_data()` and `mtk_adsp_ipc_send()`.

## Control Flow
Drivers attach private data to the IPC object, send request or response messages through mailbox channels, and receive inbound firmware messages through the registered callback.

## Dependencies
It includes device, type, mailbox controller, and mailbox client headers.

## Integration Points
MediaTek audio DSP drivers and mailbox infrastructure integrate through this IPC wrapper.

## Risks
Request/response channel confusion can deadlock or lose messages. Private data lifetime must outlive callbacks from mailbox receive paths.

## Test/Build Signals
Build signals are MediaTek ADSP drivers. Runtime signals include mailbox send success, response callback delivery, firmware boot IPC, and driver remove cleanup.
