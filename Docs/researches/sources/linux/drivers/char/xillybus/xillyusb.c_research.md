# Research: sources/linux/drivers/char/xillybus/xillyusb.c

## Purpose
Implements the USB transport variant of Xillybus. It discovers stream topology over a USB control/data protocol, creates character devices from the IDT, manages per-channel software FIFOs and per-endpoint URB pools, and presents FPGA streams with read/write/seek/poll semantics similar to the PCIe/OF version.

## Important APIs/Data Structures
- `struct xillyfifo`: generic in-memory circular FIFO used between URB completion and file operations.
- `struct xillyusb_endpoint`: endpoint-local URB pool, software FIFO, work item, drain state, and shutdown coordination.
- `struct xillyusb_channel`: per-stream file-operation state, including open flags, per-direction policies, checkpoints, and optional input/output backing objects.
- `struct xillyusb_dev`: device-wide state containing channels, base endpoints, global error state, workqueues, and message protocol bookkeeping.
- Core routines such as `process_bulk_in()`, `xillyusb_send_opcode()`, `flush_downstream()`, `xillyusb_discovery()`, `xillyusb_open()`, `xillyusb_read()`, `xillyusb_write()`, and `xillyusb_disconnect()`.

## Control Flow
Module init allocates a global wakeup workqueue and registers the USB driver. Probe allocates `xillyusb_dev`, sets up two foundational endpoints (message BULK OUT and inbound BULK IN), primes inbound URBs, then starts discovery. Discovery sends `OPCODE_QUIESCE`, bootstraps a fake upstream channel to receive the IDT, requests and CRC-validates that IDT, parses channel descriptors, and finally creates device nodes through `xillybus_init_chrdev()`. Runtime inbound traffic arrives in URB completions, gets queued onto filled-buffer lists, and is parsed by `bulk_in_work()` / `process_bulk_in()` into channel FIFOs or control opcodes such as EOF and checkpoint acknowledgments. Runtime outbound traffic is staged in software FIFOs, drained into URBs by `try_queue_bulk_out()`, and synchronized to the FPGA through explicit checkpoint opcodes in `flush_downstream()`. File open lazily allocates per-channel FIFOs or output endpoints, sends initial checkpoint/push commands, and sets exclusivity flags. Release sends close opcodes, waits for inbound EOF where required, quiesces outbound endpoints, and drops references. Disconnect removes device nodes, tries a final quiesce, reports a global device error, kills URBs, and schedules wakeups so blocked userspace exits.

## Dependencies
- USB core, bulk URBs, anchors, endpoint-type checks, and disconnect semantics.
- Shared `/dev` helper API from `xillybus_class.h`.
- Kernel workqueues, wait queues, CRC32, mutex/spinlock synchronization, and userspace copy helpers.

## Integration Points
This file reuses the same device-node creation helper as the PCIe/OF Xillybus stack but otherwise implements its own transport protocol and buffering model. It bridges USB bulk endpoints to a stream abstraction, uses opcodes to synchronize with FPGA logic, and exposes the resulting channels as character devices named from the discovered IDT.

## Risks
The driver has several intertwined state machines: URB lifecycle, software FIFO fill/drain, checkpoint-based flushing, EOF/error signaling, and disconnect races. It relies on strict protocol correctness for opcode counters, channel IDs, and IDT CRC. Disconnect handling is especially delicate because the driver opts into `soft_unbind`, so it must quiesce outstanding URBs and wake blocked callers explicitly.

## Test/Build Signals
Build signals include clean compilation against USB, workqueue, and class-helper APIs. Runtime confidence comes from successful endpoint setup, valid IDT discovery, correct `/dev` node creation, stable bulk IN/OUT traffic, correct blocking and nonblocking behavior, successful flush/seek semantics, and graceful teardown on disconnect or global I/O error.
