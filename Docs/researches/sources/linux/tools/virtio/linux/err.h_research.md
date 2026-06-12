# Research: sources/linux/tools/virtio/linux/err.h

## Purpose
Provides kernel-style encoded error pointer helpers for userspace virtio code.

## Important APIs/data structures
Important declarations/macros include `#define ERR_H`, `#define MAX_ERRNO	4095`, `#define IS_ERR_VALUE(x) unlikely((x) >= (unsigned long)-MAX_ERRNO)`, `static inline void * __must_check ERR_PTR(long error)`, `static inline long __must_check PTR_ERR(const void *ptr)`, `static inline long __must_check IS_ERR(const void *ptr)`, `static inline long __must_check IS_ERR_OR_NULL(const void *ptr)`.

Observed top-level signals: `#define ERR_H`, `#define MAX_ERRNO	4095`, `#define IS_ERR_VALUE(x) unlikely((x) >= (unsigned long)-MAX_ERRNO)`, `static inline void * __must_check ERR_PTR(long error)`, `static inline long __must_check PTR_ERR(const void *ptr)`, `static inline long __must_check IS_ERR(const void *ptr)`, `static inline long __must_check IS_ERR_OR_NULL(const void *ptr)`.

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
