# Research: sources/linux/tools/virtio/ringtest/virtio_ring_poll.c

## Purpose
Feature wrapper that builds the legacy virtio ring backend with polling behavior enabled.

## Important APIs/data structures
Defines `RING_POLL` and includes `virtio_ring_0_9.c` as the implementation body.

Observed top-level signals: `#define RING_POLL 1`.

## Control flow
Compilation specializes the shared backend through preprocessor conditionals.

## Dependencies
Depends entirely on `virtio_ring_0_9.c` and `main.h`.

## Integration points
Produces a polling variant for ringtest comparisons.

## Risks
Polling changes notification cost and CPU usage, so results are not directly comparable to interrupt/eventfd mode without context.

## Test/build signals
The ringtest Makefile should build and run this variant without stalls.
