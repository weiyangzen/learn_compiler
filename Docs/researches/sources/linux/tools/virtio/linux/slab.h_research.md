# Research: sources/linux/tools/virtio/linux/slab.h

## Purpose
Defines allocation flags used by kernel-style allocation wrappers.

## Important APIs/data structures
Important declarations/macros include `#define GFP_KERNEL 0`, `#define GFP_ATOMIC 0`, `#define __GFP_NOWARN 0`, `#define __GFP_ZERO 0`.

Observed top-level signals: `#define GFP_KERNEL 0`, `#define GFP_ATOMIC 0`, `#define __GFP_NOWARN 0`, `#define __GFP_ZERO 0`.

## Control flow
This file has no independent runtime loop; it is included by imported kernel virtio/vhost code or tests during compilation.

## Dependencies
Direct dependencies: none beyond the including translation unit.

## Integration points
It is part of the local shim layer that lets kernel virtio headers and driver code compile in userspace under tools/virtio.

## Risks
Stub semantics may be weaker than real kernel semantics, especially for ordering, allocation, DMA, and locking APIs. Keep userspace-only assumptions out of shared kernel code.

## Test/build signals
The relevant signal is successful compilation of `virtio_test`, `vringh_test`, `vhost_net_test`, and ringtest variants that include this shim.
