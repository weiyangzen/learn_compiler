# Research: sources/linux/tools/virtio/linux/spinlock.h

## Purpose
Maps kernel spinlock APIs to `pthread_mutex_t` for userspace virtio tests.

## Important APIs/data structures
Important declarations/macros include `#define SPINLOCK_H_STUB`, `static inline void spin_lock_init(spinlock_t *lock)`, `static inline void spin_lock(spinlock_t *lock)`, `static inline void spin_unlock(spinlock_t *lock)`, `static inline void spin_lock_bh(spinlock_t *lock)`, `static inline void spin_unlock_bh(spinlock_t *lock)`, `static inline void spin_lock_irq(spinlock_t *lock)`, `static inline void spin_unlock_irq(spinlock_t *lock)`, `static inline void spin_lock_irqsave(spinlock_t *lock, unsigned long f)`, `static inline void spin_unlock_irqrestore(spinlock_t *lock, unsigned long f)`.

Observed top-level signals: `#define SPINLOCK_H_STUB`, `static inline void spin_lock_init(spinlock_t *lock)`, `static inline void spin_lock(spinlock_t *lock)`, `static inline void spin_unlock(spinlock_t *lock)`, `static inline void spin_lock_bh(spinlock_t *lock)`, `static inline void spin_unlock_bh(spinlock_t *lock)`, `static inline void spin_lock_irq(spinlock_t *lock)`, `static inline void spin_unlock_irq(spinlock_t *lock)`, `static inline void spin_lock_irqsave(spinlock_t *lock, unsigned long f)`.

## Control flow
This file has no independent runtime loop; it is included by imported kernel virtio/vhost code or tests during compilation.

## Dependencies
Direct dependencies: `#include <pthread.h>`.

## Integration points
It is part of the local shim layer that lets kernel virtio headers and driver code compile in userspace under tools/virtio.

## Risks
Stub semantics may be weaker than real kernel semantics, especially for ordering, allocation, DMA, and locking APIs. Keep userspace-only assumptions out of shared kernel code.

## Test/build signals
The relevant signal is successful compilation of `virtio_test`, `vringh_test`, `vhost_net_test`, and ringtest variants that include this shim.
