# Research: sources/linux/tools/virtio/asm/barrier.h

## Purpose
Provides userspace stand-ins for kernel/architecture memory barrier primitives used by virtio tests.

## Important APIs/data structures
Important declarations/macros include `#define barrier() asm volatile("" ::: "memory")`, `#define virt_mb() __sync_synchronize()`, `#define virt_rmb() barrier()`, `#define virt_wmb() barrier()`, `#define virt_store_mb(var, value)  do { \`, `#define dmb(opt) asm volatile("dmb " #opt : : : "memory")`, `#define virt_mb() __sync_synchronize()`, `#define virt_rmb() dmb(ishld)`, `#define virt_wmb() dmb(ishst)`, `#define virt_store_mb(var, value)  do { WRITE_ONCE(var, value); dmb(ish); } while (0)`.

Observed top-level signals: `#define barrier() asm volatile("" ::: "memory")`, `#define virt_mb() __sync_synchronize()`, `#define virt_rmb() barrier()`, `#define virt_wmb() barrier()`, `#define virt_store_mb(var, value)  do { \`.

## Control flow
This file has no independent runtime loop; it is included by imported kernel virtio/vhost code or tests during compilation.

## Dependencies
Direct dependencies: `#include <stdlib.h>`.

## Integration points
It is part of the local shim layer that lets kernel virtio headers and driver code compile in userspace under tools/virtio.

## Risks
Stub semantics may be weaker than real kernel semantics, especially for ordering, allocation, DMA, and locking APIs. Keep userspace-only assumptions out of shared kernel code.

## Test/build signals
The relevant signal is successful compilation of `virtio_test`, `vringh_test`, `vhost_net_test`, and ringtest variants that include this shim.
