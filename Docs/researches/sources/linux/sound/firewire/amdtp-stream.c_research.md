# Research: sources/linux/sound/firewire/amdtp-stream.c

## Purpose

`amdtp-stream.c` is the generic FireWire AMDTP/CIP streaming engine for ALSA. It manages stream initialization, PCM hardware constraints, rate/SYT timing, packet descriptor generation, CIP header creation and validation, isochronous context queueing, PCM pointer/period updates, streaming error handling, and multi-stream domain start/stop coordination.

## Important APIs and Data Structures

- Exported stream APIs include `amdtp_stream_init()`, `amdtp_stream_destroy()`, `amdtp_stream_add_pcm_hw_constraints()`, `amdtp_stream_set_parameters()`, `amdtp_stream_get_max_payload()`, `amdtp_stream_pcm_prepare()`, `amdtp_stream_update()`, and `amdtp_stream_pcm_abort()`.
- Exported domain APIs include `amdtp_domain_init()`, `amdtp_domain_destroy()`, `amdtp_domain_add_stream()`, `amdtp_domain_start()`, `amdtp_domain_stop()`, `amdtp_domain_stream_pcm_pointer()`, and `amdtp_domain_stream_pcm_ack()`.
- `amdtp_syt_intervals[]` and `amdtp_rate_table[]` map CIP sampling-frequency codes to SYT intervals and sample rates.
- Packet sequencing uses `struct pkt_desc`, `struct seq_desc`, stream packet descriptor lists, replay caches, DBC state, cycle counters, and per-direction `ctx_data`.
- The engine delegates protocol-specific payload conversion through `s->process_ctx_payloads`.

## Control Flow

Initialization allocates protocol-private storage, records the FireWire unit, direction, flags, CIP format, payload callback, mutex, period work, and wait queue. Parameter setup validates the requested rate, sets sampling-frequency code, data-block size, SYT interval, transfer delay, and PCM frame multiplier.

PCM constraints describe block/interleaved/joint-duplex mmap streams with no-period-wakeup support and constrain period time to 250 usec through 250 msec. Blocking streams add rules to align period and buffer sizes to the current SYT interval.

Domain start selects an output stream as IRQ target, chooses event period/buffer defaults when needed, computes queue size, optionally associates streams for sequence replay, and starts every stream. Stream start allocates ISO packet buffers, creates a FireWire ISO context with header storage, initializes direction-specific sequence/cache state, allocates packet descriptors, queues an initial ring of empty receive or transmit packets, and starts the ISO context.

Callbacks begin in `amdtp_stream_first_callback()`, skip or drop initial packets until all contexts are aligned, then switch to steady-state packet processing. Receive-context processing generates future transmit packet descriptors, fills protocol payloads, builds CIP headers, schedules IRQs at period boundaries on the IRQ target, and queues outgoing packets. Transmit-context processing parses received context headers and CIP headers, detects cycle/DBC discontinuity, invokes protocol payload processing, optionally caches sequences for replay, and queues new receive packets.

PCM pointer updates happen after payload processing by accumulating data blocks times the PCM frame multiplier. Period elapsed notifications are dispatched via high-priority work to avoid deadlocks with FireWire completion flushing and ALSA PCM locks. Errors cancel streams, mark the PCM pointer as XRUN, and stop active PCM substreams.

## Dependencies

The file depends on Linux FireWire core and OHCI ISO context APIs, packet-buffer helpers, ALSA PCM/parameter APIs, workqueues, mutexes, wait queues, tracepoints from `amdtp-stream-trace.h`, and protocol flags/types from `amdtp-stream.h`.

## Integration Points

Protocol-specific files such as `amdtp-am824.c` call into this engine and provide payload callbacks. Family-specific FireWire drivers create domains, add streams with negotiated channel/speed values, set PCM period/buffer targets, start/stop domains around device streaming, and use pointer/ack helpers from their ALSA PCM ops. The tracepoint connects packet activity to kernel tracing.

## Risks

The code is highly timing-sensitive: OHCI cycle counter wraparound, SYT offsets, transfer delay, DBC continuity, and queue sizing must remain consistent across input and output contexts. Initial skip/drop callbacks coordinate multiple streams and can deadlock or underrun if readiness is miscomputed. Sequence replay depends on valid transmit caches and association between streams. Period notifications intentionally use workqueue context to avoid AB/BA locking; calling ALSA period APIs directly in completion context would be risky. Packet discontinuity or queueing errors cancel streams and force XRUN behavior.

## Test and Build Signals

Build signals include tracepoint generation, exported symbols in `snd-firewire-lib`, and successful compilation with FireWire and ALSA PCM support. Runtime validation should cover supported rates from 32 kHz through 192 kHz, blocking and nonblocking packet sequences, streams with and without CIP headers, DBC discontinuity detection, jumbo/empty packet quirks, domain start/stop with multiple streams, no-period-wakeup pointer/ack polling, period wakeups through workqueue, bus-reset `amdtp_stream_update()`, XRUN cancellation on queue/parse errors, and useful `amdtp_packet` trace output.
