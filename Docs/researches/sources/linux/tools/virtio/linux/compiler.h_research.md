# Research: sources/linux/tools/virtio/linux/compiler.h

## Purpose
Defines compiler and access annotation shims such as `READ_ONCE`, `WRITE_ONCE`, `__user`, and alignment attributes.

## Important APIs/data structures
Important declarations/macros include `#define LINUX_COMPILER_H`, `#define __user`, `#define WRITE_ONCE(var, val) \`, `#define READ_ONCE(var) (*((volatile typeof(var) *)(&(var))))`, `#define __aligned(x) __attribute((__aligned__(x)))`, `#define data_race(expr)							\`, `#define __must_check`, `#include "../../../include/linux/compiler_types.h"`.

Observed top-level signals: `#define LINUX_COMPILER_H`, `#define __user`, `#define WRITE_ONCE(var, val) \`, `#define READ_ONCE(var) (*((volatile typeof(var) *)(&(var))))`, `#define __aligned(x) __attribute((__aligned__(x)))`.

## Control flow
This file has no independent runtime loop; it is included by imported kernel virtio/vhost code or tests during compilation.

## Dependencies
Direct dependencies: `#include "../../../include/linux/compiler_types.h"`.

## Integration points
It is part of the local shim layer that lets kernel virtio headers and driver code compile in userspace under tools/virtio.

## Risks
Stub semantics may be weaker than real kernel semantics, especially for ordering, allocation, DMA, and locking APIs. Keep userspace-only assumptions out of shared kernel code.

## Test/build signals
The relevant signal is successful compilation of `virtio_test`, `vringh_test`, `vhost_net_test`, and ringtest variants that include this shim.
