# Research: sources/linux/sound/soc/intel/avs/ipc.c

## Purpose
Implements AVS host-to-DSP IPC sequencing, response/notification processing, D0ix coordination, and DSP recovery.

## Important APIs/data structures
Key APIs are `avs_dsp_send_msg*()`, `avs_dsp_send_pm_msg*()`, `avs_dsp_send_rom_msg*()`, `avs_dsp_process_response()`, `avs_dsp_interrupt_control()`, `avs_ipc_init()`, `avs_ipc_block()`, and D0ix helpers `avs_dsp_disable_d0ix()/enable_d0ix()`. It uses `struct avs_ipc`, completions, `rx_lock`, `msg_mutex`, delayed work, and recovery work.

## Control flow
Send paths optionally wake the DSP to D0i0, initialize receive state, copy payload to downlink SRAM, write HIPC request registers, wait for busy completion, copy reply payload, and optionally schedule delayed D0ix. ROM messages are special: they are sent while the main core is stalled and wait only for done completion. Response processing separates solicited replies from notifications. Notifications handle FW_READY, log-buffer status, exceptions, and payload-bearing events. Exceptions stop active PCMs, disable cores, reboot firmware, and re-enable runtime PM.

## Dependencies
Depends on chip-specific HIPC specs/ops, AVS message formats, SRAM mailbox helpers, debug log handlers, ALSA PCM stop APIs, runtime PM, and firmware boot functions.

## Integration points
All higher-level IPC wrappers in AVS messages/topology/path code depend on this transport. Interrupt handlers in platform files call `avs_dsp_process_response()` to complete waits and dispatch notifications.

## Risks
IPC is concurrency-sensitive: missed completions, notification interleaving, or wrong ready state can cause timeouts and recovery. Timeout handling intentionally treats it as an exception and reboots the DSP. D0ix disable-depth balance affects power and communication reliability.

## Test/build signals
Build signals are AVS core linkage. Runtime signals include IPC timeout/error logs, FW_READY completion, firmware trace notifications, recovery messages, and correct suspend/resume PM IPC behavior.
