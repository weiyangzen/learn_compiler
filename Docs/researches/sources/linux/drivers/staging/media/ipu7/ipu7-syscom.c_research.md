# Research: sources/linux/drivers/staging/media/ipu7/ipu7-syscom.c

## Purpose
This file implements low-level syscom queue token access for IPU7 firmware communication. It reads firmware-maintained queue indices, returns token slots for output responses or input commands, advances queue indices after consumption/production, and exposes queue parameter lookup from a firmware syscom config blob.

## Important APIs/Data Structures
- `ipu7_syscom_get_token()` returns a pointer to the next readable output token or writable input token, or `NULL` if output is empty/input is full.
- `ipu7_syscom_put_token()` advances the read index for output queues or write index for input queues modulo queue capacity.
- `ipu7_syscom_get_queue_config()` returns the queue parameter array immediately following `struct syscom_config_s`.
- `struct ipu7_syscom_context` and `struct syscom_queue_config` from the header hold queue counts, index MMIO base, token memory, token size, and capacity.

## Control Flow
`ipu7_syscom_get_token()` computes the MMIO index address for queue `q`, reads write and read indices, branches on whether `q` is an output queue, and calculates a token pointer only when the queue state permits it. `ipu7_syscom_put_token()` selects the index field to update for the queue direction, reads the current value, increments it modulo `max_capacity`, and writes it back.

## Dependencies
The file depends on Linux MMIO accessors, exported symbol support, firmware syscom ABI structures, and local IPU7/syscom headers.

## Integration Points
Firmware ISYS code uses this token layer to send commands to and read responses from firmware queues. `isys_isr_one()` indirectly consumes responses through firmware helpers backed by these queues. The exported symbols are placed in the `INTEL_IPU7` namespace for use by other IPU7 modules.

## Risks
There is no explicit range check for queue index `q`; callers must pass a valid queue id. Queue full/empty logic relies on the one-empty-slot ring convention for input queues. Token pointer arithmetic is performed on `void *`, relying on compiler support used in the kernel. Incorrect `max_capacity` or token size from firmware config would corrupt queue traversal.

## Test/Build Signals
Build validates ABI field offsets and namespace exports. Runtime signals include successful firmware command submission/response draining, no `NULL` tokens when queues should be available, and stable ring index wraparound under sustained streaming.
