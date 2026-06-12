# Research: sources/linux/tools/virtio/linux/bug.h

## Purpose
Maps kernel `BUG()` and `BUG_ON()` helpers to userspace abort/assert behavior.

## Important APIs/data structures
Important declarations/macros include `#define _LINUX_BUG_H`, `#define BUG_ON(__BUG_ON_cond) assert(!(__BUG_ON_cond))`, `#define BUG() abort()`, `#include <asm/bug.h>`.

Observed top-level signals: `#define _LINUX_BUG_H`, `#define BUG_ON(__BUG_ON_cond) assert(!(__BUG_ON_cond))`, `#define BUG() abort()`.

## Control flow
This file has no independent runtime loop; it is included by imported kernel virtio/vhost code or tests during compilation.

## Dependencies
Direct dependencies: `#include <asm/bug.h>`.

## Integration points
It is part of the local shim layer that lets kernel virtio headers and driver code compile in userspace under tools/virtio.

## Risks
Stub semantics may be weaker than real kernel semantics, especially for ordering, allocation, DMA, and locking APIs. Keep userspace-only assumptions out of shared kernel code.

## Test/build signals
The relevant signal is successful compilation of `virtio_test`, `vringh_test`, `vhost_net_test`, and ringtest variants that include this shim.
