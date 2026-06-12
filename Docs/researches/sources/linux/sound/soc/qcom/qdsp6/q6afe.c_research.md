# Research: sources/linux/sound/soc/qcom/qdsp6/q6afe.c

## Purpose
`q6afe.c` implements the legacy APR Audio Front End service driver for Qualcomm QDSP6 audio ports. It translates Linux ASoC/LPASS port concepts into DSP AFE port IDs, prepares device-specific port payloads for HDMI, DisplayPort, Slimbus, I2S, TDM, codec DMA, and USB, and sends synchronous APR commands to start, stop, configure, vote clocks, and manage LPASS hardware blocks.

## Important APIs and Data Structures
Important exported APIs include `q6afe_port_get_from_id()`, `q6afe_port_start()`, `q6afe_port_stop()`, `q6afe_port_put()`, `q6afe_get_port_id()`, the `q6afe_*_port_prepare()` family, `q6afe_port_set_sysclk()`, `q6afe_set_lpass_clock()`, `q6afe_vote_lpass_core_hw()`, and `q6afe_unvote_lpass_core_hw()`.

Core state is held in `struct q6afe`, which owns the APR device, service API info, a serialized command lock, a wait queue, and a protected list of active `struct q6afe_port` objects. Each `q6afe_port` stores its DSP port ID, virtual token, config type, cached port config union, optional TDM slot mapping config, wait queue, command result, and kref. The large `port_maps[]` table is the central virtual DAI ID to DSP AFE port ID mapping.

DSP payload types include `afe_port_cmd_device_start`, `afe_port_cmd_device_stop`, `afe_port_cmd_set_param_v2`, `afe_svc_cmd_set_param`, per-device config structs, clock config structs, and LPASS core vote/devote structs.

## Control Flow
Probe allocates `struct q6afe`, queries q6core service version info, initializes locks/lists/waits, stores driver data, and populates child platform devices.

Port users call `q6afe_port_get_from_id()`, which validates the virtual ID, maps it to a DSP port ID, derives the needed AFE parameter type, allocates a `q6afe_port`, and inserts it into `afe->port_list`. A caller then prepares a format-specific cached config through `q6afe_hdmi_port_prepare()`, `q6afe_slim_port_prepare()`, `q6afe_i2s_port_prepare()`, `q6afe_tdm_port_prepare()`, `q6afe_cdc_dma_port_prepare()`, or `q6afe_usb_port_prepare()`.

`q6afe_port_start()` sends `AFE_PORT_CMD_SET_PARAM_V2` for the cached port config, optionally sends TDM slot mapping, then sends `AFE_PORT_CMD_DEVICE_START`. `q6afe_port_stop()` sends `AFE_PORT_CMD_DEVICE_STOP`. Synchronous sends funnel through `afe_apr_send_pkt()`, which serializes on `afe->lock`, clears the target result, sends APR, and waits up to `TIMEOUT_MS` for the expected opcode. `q6afe_callback()` receives APR responses, finds the port by token or uses the global clock token, records status, and wakes the relevant wait queue.

Clock control uses either port-scoped parameter sends or the global service parameter command, depending on clock ID. LPASS hardware votes send remote core vote commands and wait for `AFE_CMD_RSP_REMOTE_LPASS_CORE_HW_VOTE_REQUEST`; unvotes are fire-and-forget APR sends.

## Dependencies
This file depends on APR transport (`linux/soc/qcom/apr.h`), ASoC and PCM headers, LPASS port DT bindings, `q6core_get_svc_api_info()`, QDSP errno constants, and public config declarations from `q6afe.h`. It also depends on common LPASS port IDs from `../common.h` through the header.

## Integration Points
The driver is registered as an APR driver with compatible `qcom,q6afe`. Child DAI or clock drivers use the exported symbols to bind a Linux DAI ID to a DSP AFE port, configure that port, and start or stop it during ASoC runtime operations. `q6dsp-lpass-clocks.c` can call `q6afe_set_lpass_clock()`, `q6afe_vote_lpass_core_hw()`, and `q6afe_unvote_lpass_core_hw()` through a clock descriptor.

## Risks
The command path is globally serialized per AFE device, so a delayed DSP response can block unrelated AFE operations until timeout. Port lookup depends on APR tokens matching virtual port IDs, so token reuse before callback completion is guarded only by list/kref behavior. Several visible source issues are worth auditing in build context: duplicated declarations/lines, duplicated macro definitions, and some error paths where a returned existing port increments the kref but also logs "already open". USB preparation calls parameter sends from inside a `void` prepare function, so caller-visible error propagation is limited.

## Test and Build Signals
Useful build signals include successful compilation of the APR driver, exported symbol resolution for AFE users, and no duplicate-definition warnings promoted by local compiler settings. Runtime signals are APR response logs, AFE command timeout logs, DSP status errors, correct ALSA DAI startup/shutdown behavior, and successful clock prepare/unprepare through the LPASS clock provider.
