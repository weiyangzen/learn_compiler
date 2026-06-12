# Research: sources/linux/tools/virtio/ringtest/virtio_ring_inorder.c

## Purpose
Feature wrapper that builds the legacy virtio ring backend with in-order processing enabled.

## Important APIs/data structures
Defines `INORDER` and includes `virtio_ring_0_9.c` as the implementation body.

Observed top-level signals: `#define INORDER 1`.

## Control flow
Compilation specializes the shared backend through preprocessor conditionals.

## Dependencies
Depends entirely on `virtio_ring_0_9.c` and `main.h`.

## Integration points
Produces an in-order variant for ringtest comparisons.

## Risks
Because it includes another C file, line-level diagnostics and symbol ownership point back to the shared implementation.

## Test/build signals
The ringtest Makefile should build a distinct executable for this variant.
