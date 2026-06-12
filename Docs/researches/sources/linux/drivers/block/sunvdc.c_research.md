# Research: sources/linux/drivers/block/sunvdc.c

## Purpose
This driver exposes Sun Logical Domains virtual disks (`vdc-port`) as Linux block devices. It handles the VIO/LDC handshake, manages a transmit descriptor ring, submits block requests to the hypervisor peer, services ACKs, issues auxiliary control commands, and recovers from link resets.

## Important APIs/Data Structures
- `struct vdc_port` is the core per-device state: VIO driver state, gendisk, descriptor ring bookkeeping, negotiated disk attributes, blk-mq tag set, reset work, and drain settings.
- `vdc_send_attr`, `vdc_handle_attr`, `vdc_handshake_complete`, and `vdc_event` implement the VIO control-plane handshake and packet processing.
- `__send_request` serializes a block request into a `vio_disk_desc`, maps SG data through LDC cookies, and triggers transmission.
- `vdc_queue_rq` is the blk-mq entry point; `vdc_end_one` handles completion of one ring slot.
- `generic_request` is a synchronous helper for flush and disk-attribute operations that reuse the descriptor-ring transport.
- `vdc_ldc_reset`, `vdc_requeue_inflight`, and `vdc_queue_drain` implement failure recovery and queue draining.
- Probe/remove flow is handled by `vdc_port_probe` and `vdc_port_remove`.

## Control Flow
Module init allocates a workqueue, registers a block major, and registers the VIO driver. Probing a `vdc-port` allocates `vdc_port`, initializes VIO/LDC state, allocates the transmit ring, performs the handshake, and then calls `probe_disk` to build the blk-mq disk from negotiated attributes. During normal I/O, `vdc_queue_rq` grabs ring space, maps the request, and transmits a descriptor. ACK packets advance the ring and complete requests. Control requests like flush or geometry retrieval use `generic_request` and wait on a completion. Reset events queue work that stops queues, requeues in-flight requests, tears down and rebuilds the LDC/ring state, and restarts the handshake.

## Dependencies
Depends on the SPARC VIO/LDC stack, blk-mq, request mapping helpers, workqueues, completions, delayed work, and CD-ROM/ioctl support for virtual optical media.

## Integration Points
Integrates with the Sun virtual I/O bus (`vio_driver`), the Linux block layer, and the machine description (`mdesc`) APIs for per-port properties like timeout. It also uses media-type and protocol-version details negotiated with the LDOM server.

## Risks
This code is highly stateful and transport-specific. Descriptor-ring accounting, LDC cookie mapping, and reset recovery must stay synchronized or requests can be lost or double-completed. The driver also treats some errors by forcing a connection reset, so handshake drift or unexpected server packets can be disruptive rather than degradable.

## Test/Build Signals
There are no local tests. Build signals are successful SPARC-specific compilation. Runtime signals include successful VIO handshake, disk discovery, request completion through ACKs, and clean recovery from `LDC_EVENT_RESET`.
