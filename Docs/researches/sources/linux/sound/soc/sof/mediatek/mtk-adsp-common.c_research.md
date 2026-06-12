# Research: sources/linux/sound/soc/sof/mediatek/mtk-adsp-common.c

## Purpose
Provides common MediaTek ADSP helpers for panic dumps, mailbox IPC send/receive, BAR mapping, and PCM pointer handling.

## Important APIs/Data Structures
Exports `mtk_adsp_dump()`, `mtk_adsp_send_msg()`, `mtk_adsp_handle_reply()`, `mtk_adsp_handle_request()`, `mtk_adsp_get_bar_index()`, `mtk_adsp_stream_pcm_hw_params()`, and `mtk_adsp_stream_pcm_pointer()`. Uses Xtensa oops structures, `struct adsp_priv`, SOF IPC message state, and `struct sof_ipc_stream_posn`.

## Control Flow
Panic dump reads oops, panic info, and stack from the mailbox and prints Xtensa diagnostics. Sending writes the host-box payload then raises MTK ADSP IPC. Reply handling processes SOF IPC replies under `ipc_lock`. Request handling distinguishes panic magic from normal incoming messages and sends an IPC response after handling normal requests. PCM pointer reads stream position from DSP IPC data and converts host bytes to frames.

## Dependencies
Depends on MTK ADSP IPC firmware framework, SOF mailbox helpers, SOF Xtensa dump helpers, SOF PCM lookup helpers, and generic IPC processing.

## Integration Points
MT8186/MT8195 ops use these callbacks for `send_msg`, panic/debug dump, BAR mapping, `pcm_hw_params`, and `pcm_pointer`.

## Risks
Panic parsing trusts firmware-provided header size up to `EXCEPT_MAX_HDR_SIZE`. Pointer reporting depends on stream lookup by DAI and IPC position reads. Missing MTK IPC response on request path could stall firmware.

## Test/Build Signals
Exported symbols are imported by platform modules. Runtime validation includes IPC round trips, DSP panic dumps, normal DSP request handling, and ALSA pointer updates.
