# Research: sources/linux/drivers/firmware/mtk-adsp-ipc.c

## Purpose
Provides MediaTek ADSP mailbox IPC plumbing for clients that exchange requests and replies with an audio DSP.

## Important APIs/data structures
Exports `mtk_adsp_ipc_send()`. Uses `struct mtk_adsp_ipc`, channel records, `MTK_ADSP_MBOX_REPLY`, `MTK_ADSP_MBOX_REQUEST`, and channel names `rx`/`tx` from public MediaTek firmware headers.

## Control flow
Probe inherits the parent OF node, allocates IPC state, requests `rx` and `tx` mailbox channels, installs the RX callback, and stores driver data. The callback dispatches reply or request to client ops. Remove frees channels.

## Dependencies
Uses mailbox client APIs, platform driver infrastructure, MediaTek ADSP IPC public header, and device-tree parent linkage.

## Integration points
Built-in platform driver named `mtk-adsp-ipc`; clients use exported send and callback ops.

## Risks
Client callback pointers must be valid before inbound messages. Channel index validation protects sends, but callback default logs unexpected indices only.

## Test/build signals
Built as a built-in platform driver. Runtime signal is successful request of `rx`/`tx` channels and correct callback dispatch for reply/request messages.
