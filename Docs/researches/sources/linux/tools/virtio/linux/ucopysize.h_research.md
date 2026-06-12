# Research: sources/linux/tools/virtio/linux/ucopysize.h

## Purpose
Provides usercopy overflow hook compatibility.

## Important APIs/data structures
Important declarations/macros include `#define __LINUX_UCOPYSIZE_H__`, `static inline void copy_overflow(int size, unsigned long count)`, `#include <linux/bug.h>`.

Observed top-level signals: `#define __LINUX_UCOPYSIZE_H__`, `static inline void copy_overflow(int size, unsigned long count)`.

## Control flow
This file has no independent runtime loop; it is included by imported kernel virtio/vhost code or tests during compilation.

## Dependencies
Direct dependencies: `#include <linux/bug.h>`.

## Integration points
It is part of the local shim layer that lets kernel virtio headers and driver code compile in userspace under tools/virtio.

## Risks
Stub semantics may be weaker than real kernel semantics, especially for ordering, allocation, DMA, and locking APIs. Keep userspace-only assumptions out of shared kernel code.

## Test/build signals
The relevant signal is successful compilation of `virtio_test`, `vringh_test`, `vhost_net_test`, and ringtest variants that include this shim.
