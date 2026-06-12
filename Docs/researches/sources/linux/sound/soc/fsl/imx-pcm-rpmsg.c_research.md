# Research: sources/linux/sound/soc/fsl/imx-pcm-rpmsg.c

## Purpose
`imx-pcm-rpmsg.c` is the ALSA PCM component that sends PCM lifecycle, buffer, pointer, and power-management commands to a remote M-core over rpmsg. It maintains message state, workqueue serialization, fixed DMA buffers, low-power audio behavior, and ALSA component callbacks.

## Important APIs/Data Structures
- `imx_rpmsg_pcm_hardware` defines RPMSG PCM hardware limits.
- `struct rpmsg_info` from `imx-pcm-rpmsg.h` stores the rpmsg endpoint, message array, workqueue, locks, callbacks, timers, and completions.
- `imx_rpmsg_pcm_send_message()` serializes `rpmsg_send()` and waits for type A/B responses.
- Component callbacks include `open`, `close`, `hw_params`, `prepare`, `trigger`, `pointer`, `ack`, and `pcm_new`.
- PM callbacks send TX/RX suspend/resume commands and manage CPU latency QoS.

## Control Flow
Probe allocates `rpmsg_info`, finds the parent `rpmsg_device`, creates an ordered high-priority workqueue, initializes all protocol headers, locks, and completions, then registers the ASoC component. Open sends TX/RX open, resets buffer counters, sizes runtime constraints from the `fsl_rpmsg` CPU DAI, and creates a per-stream timer. `hw_params` translates ALSA rate/format/channels into protocol fields. Trigger start queues a buffer command followed by start; stop queues terminate and clears counters; pause/resume map to pause/restart unless low-power audio keeps the remote stream alive. Workqueue processing coalesces notification messages and sends non-notification commands in order. Incoming rpmsg callbacks in `imx-audio-rpmsg.c` update period tails and call the registered DMA-complete callback.

## Dependencies
- Depends on rpmsg, the `fsl_rpmsg` CPU DAI private data, DMA buffer APIs, ASoC component callbacks, and protocol definitions in `imx-pcm-rpmsg.h`.
- Expects platform IDs `"rpmsg-audio-channel"` and `"rpmsg-micfil-channel"` created by the rpmsg bus glue.

## Integration Points
- The machine driver `imx-rpmsg.c` selects this component by platform name.
- `imx-audio-rpmsg.c` supplies command responses and period notifications.
- Low-power audio integrates with `fsl_rpmsg` fields `enable_lpa` and `force_lpa`.

## Risks
- The ring-workqueue full test treats equal read/write indexes as full, relying on `work_write_index` starting at one; off-by-one mistakes can drop messages.
- Many command send errors are ignored by callers, especially `hw_params`.
- Low-power ack logic depends on ALSA application pointer timing and timer coalescing, so underruns can occur if notifications are delayed too long.
- Fixed buffer physical addresses are sent as 32-bit protocol fields.

## Test/Build Signals
- Build requires rpmsg, ASoC, and `fsl_rpmsg` support.
- Runtime signals include command responses before `RPMSG_TIMEOUT`, period elapsed callbacks, correct pointer reporting, and suspend/resume messages.
- Tests should cover normal mmap playback/capture, non-mmap low-power playback, workqueue overflow warnings, remote timeout, and platform removal cleanup.
