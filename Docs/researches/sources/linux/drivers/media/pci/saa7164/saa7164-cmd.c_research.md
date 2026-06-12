# Research: sources/linux/drivers/media/pci/saa7164/saa7164-cmd.c

## Purpose

This file implements synchronous firmware command transport on top of the SAA7164 bus ring buffers. It allocates sequence numbers, sends commands with optional splitting, waits for firmware responses, handles IRQ/deferred response signaling, maps firmware error payloads to driver error codes, and drains unrelated or timed-out responses.

## Important APIs and data structures

- `dev->cmds[]` is the command tracking array, with per-sequence `inuse`, `signalled`, `timeout`, `seqno`, `wait`, and `lock` fields.
- `saa7164_cmd_alloc_seqno()`, `saa7164_cmd_free_seqno()`, and timeout helpers manage command slots under `dev->lock`.
- `saa7164_cmd_set()` splits large request payloads into bus-sized chunks and calls `saa7164_bus_set()`.
- `saa7164_cmd_wait()` waits on a per-command wait queue for IRQ/dequeue signaling.
- `saa7164_cmd_send()` is the exported synchronous command API used by the firmware API layer.
- `saa7164_irq_dequeue()` handles responses noticed from IRQ context or deferred IRQ work.

## Control flow

A caller invokes `saa7164_cmd_send()` with unit ID, command, control selector, payload size, and a buffer. The function validates input, initializes command and response headers, allocates a sequence number, sends the command through `saa7164_cmd_set()`, then loops until the expected response payload has been fully received.

The wait loop calls `saa7164_cmd_wait()`, peeks at the response ring, and compares the response sequence with the active command. If another command's response is present, it calls `saa7164_cmd_dequeue()` to signal or clean it and then retries. If the response has an error flag, it consumes the error payload, frees the sequence number, maps firmware error codes, drains other responses, and returns an error. Valid split responses are consumed piece by piece into the caller buffer until the expected size is reached.

`saa7164_irq_dequeue()` and `saa7164_cmd_dequeue()` peek the bus, find the tracked command by sequence number, wake the wait queue when not timed out, or consume and clean timed-out responses.

## Dependencies

This file depends on `saa7164.h`, Linux wait queues, mutexes, jiffies/time helpers, and the low-level bus functions in `saa7164-bus.c`. It also relies on firmware constants such as command flags, response flags, and PVC error codes.

## Integration points

- `saa7164-api.c` uses `saa7164_cmd_send()` for all high-level firmware transactions.
- IRQ handling in core code is expected to call `saa7164_irq_dequeue()` when firmware responses arrive.
- `saa7164_bus_set()` and `saa7164_bus_get()` provide the ring-buffer transport below this sequencing layer.

## Risks

- On timeout paths inside `saa7164_cmd_send()`, the function returns immediately after marking timeout and does not free the sequence number there; later dequeue cleanup is expected.
- Split command and split response handling depends on size arithmetic and correct firmware flags.
- Response mismatch handling can repeatedly dequeue unrelated messages; the safety counter only covers one path.
- Wait timing is based on `waitsecs` and scheduling latency; stressed systems may produce long waits.
- Per-command locking uses `dev->cmds[msg->id].lock` in `saa7164_cmd_set()`, so the relationship between message id and lock index must remain valid.

## Test/build signals

Build signals include clean compilation against bus and firmware constants. Runtime signals include successful firmware commands under concurrent traffic, proper wakeups from IRQ dequeue, no sequence exhaustion, correct handling of split payloads larger than max request size, mapped firmware errors, and no persistent timed-out commands on the bus.
