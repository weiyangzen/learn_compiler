# Research: sources/linux/drivers/staging/media/meson/vdec/esparser.c

## Purpose
This file drives the Meson Elementary Stream Parser hardware. It initializes parser IRQ/reset resources, powers and configures the parser, transforms VP9 packets when needed, pads packets with a searchable start code, feeds source buffers into the hardware parser/VIFIFO, queues EOS sequences, and schedules source-buffer draining through a workqueue.

## Important APIs/Data Structures
- Parser register constants define control, fetch, FIFO pointer, config, search pattern/mask, interrupt, video buffer, and hole registers.
- `esparser_isr()` handles parser start-code-found interrupts and wakes the wait queue used by writes.
- `vp9_update_header()` prepends Amlogic 16-byte VP9 frame headers, including support for VP9 superframes.
- `esparser_pad_start_code()` pads packets to at least 4 KiB and appends a `000001ff` search pattern.
- `esparser_write_data()` programs parser fetch and waits for interrupt completion.
- Exported functions are `esparser_queue_eos()`, `esparser_queue_all_src()`, `esparser_power_up()`, and `esparser_init()`.

## Control Flow
Initialization requests the named `esparser` IRQ and exclusive reset line. Power-up resets the parser, programs fetch/search configuration, points parser video start/end registers at the session VIFIFO, allows the selected VDEC engine to add engine-specific parser configuration, clears/enables parser interrupts, and returns. The mem2mem device-run path schedules `esparser_queue_all_src()`, which locks the session and iterates queued source buffers until stop or backpressure. Each queue attempt checks VIFIFO free space and, for VP9, destination-buffer availability minus held references. It removes one source buffer, records its timestamp with the current VIFIFO write offset, optionally rewrites VP9 headers, pads/appends start code, writes the DMA buffer through parser fetch, marks the source buffer done, and increments the queued-buffer counter. EOS allocates a temporary coherent buffer and writes the codec-supplied EOS sequence.

## Dependencies
The file depends on Linux reset/IRQ/waitqueue/workqueue primitives, VB2 DMA-contig and plane-access APIs, V4L2 mem2mem queues, DOS/parser register helpers, `amvdec_session`, codec callbacks, and VDEC engine parser callbacks.

## Integration Points
`vdec.c` schedules `esparser_queue_work` on device-run and buffer completion. Codec files supply EOS data and pending-buffer counts. `vdec_1.c` provides `conf_esparser()` and VIFIFO level callbacks. Timestamp records written here are matched by `vdec_helpers.c` when destination buffers complete.

## Risks
`search_done` and the wait queue are file-global, so concurrent sessions would conflict; the core appears to serialize one current session, but this is an invariant to preserve. `vp9_update_header()` rewrites source buffer contents in place and needs spare plane capacity. If parser interrupts are lost, writes time out after `HZ/5`. VIFIFO free-space accounting includes a fixed 6 KiB internal FIFO estimate. VP9 destination throttling subtracts three buffers and can underflow if assumptions change. Source buffers are marked done when accepted by parser, not when decoded.

## Test/Build Signals
Runtime signals include successful IRQ request/reset acquisition, parser power-up, source buffers transitioning to DONE, no parser input timeout warnings, correct VP9 superframe decoding after header rewrite, EOS delivery, and VIFIFO backpressure allowing progress after capture buffers complete.
