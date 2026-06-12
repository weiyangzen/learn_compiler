# Research: sources/linux/tools/virtio/ringtest/noring.c

## Purpose
Baseline ringtest backend that removes real ring mechanics to measure framework and notification overhead.

## Important APIs/data structures
Implements the backend contract from `main.h`, including buffer enqueue/dequeue and notification toggles as minimal state operations.

Observed top-level signals: `#define _GNU_SOURCE`, `void alloc_ring(void)`, `int add_inbuf(unsigned len, void *buf, void *datap)`, `bool used_empty()`, `void disable_call()`, `bool enable_call()`, `void kick_available(void)`, `void disable_kick()`, `bool enable_kick()`.

## Control flow
Guest and host exchange state through simple variables rather than descriptor rings; notification calls model kick/call behavior only.

## Dependencies
Includes `main.h` and assertions.

## Integration points
Linked with `main.c` as the no-ring comparison point for other backend measurements.

## Risks
Because it is a synthetic baseline, it should not be interpreted as a virtio implementation.

## Test/build signals
Build and run alongside real ring backends to estimate benchmark harness overhead.
