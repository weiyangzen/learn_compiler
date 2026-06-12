# Research: sources/linux/tools/virtio/linux/topology.h

## Purpose
Minimal topology header tying CPU mask stubs into userspace builds.

## Important APIs/data structures
Important declarations/macros include `#define _LINUX_TOPOLOGY_H`, `#include <linux/cpumask.h>`.

Observed top-level signals: `#define _LINUX_TOPOLOGY_H`.

## Control flow
This file has no independent runtime loop; it is included by imported kernel virtio/vhost code or tests during compilation.

## Dependencies
Direct dependencies: `#include <linux/cpumask.h>`.

## Integration points
It is part of the local shim layer that lets kernel virtio headers and driver code compile in userspace under tools/virtio.

## Risks
Stub semantics may be weaker than real kernel semantics, especially for ordering, allocation, DMA, and locking APIs. Keep userspace-only assumptions out of shared kernel code.

## Test/build signals
The relevant signal is successful compilation of `virtio_test`, `vringh_test`, `vhost_net_test`, and ringtest variants that include this shim.
