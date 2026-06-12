# Research: sources/linux/tools/virtio/oot-stubs.h

## Purpose
Provides configuration and feature-bit stubs for attempting out-of-tree vhost module builds from tools/virtio.

## Important APIs/data structures
Important declarations/macros include `#define VIRTIO_FEATURES_BITS 128`, `#define VIRTIO_U64(b)           ((b) >> 6)`, `#include <linux/bug.h>`, `#include <linux/string.h>`, `#include <linux/virtio_features.h>`.

Observed top-level signals: `#define VIRTIO_FEATURES_BITS 128`, `#define VIRTIO_U64(b)           ((b) >> 6)`.

## Control flow
This file has no independent runtime loop; it is included by imported kernel virtio/vhost code or tests during compilation.

## Dependencies
Direct dependencies: `#include <linux/bug.h>`, `#include <linux/string.h>`, `#include <linux/virtio_features.h>`.

## Integration points
It is part of the local shim layer that lets kernel virtio headers and driver code compile in userspace under tools/virtio.

## Risks
Stub semantics may be weaker than real kernel semantics, especially for ordering, allocation, DMA, and locking APIs. Keep userspace-only assumptions out of shared kernel code.

## Test/build signals
The relevant signal is successful compilation of `virtio_test`, `vringh_test`, `vhost_net_test`, and ringtest variants that include this shim.
