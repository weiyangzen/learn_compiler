# Research: sources/linux/block/blk-ioprio.h

## Purpose
This header defines the compile-time interface for the block-cgroup I/O-priority helper. It lets submit-side code call `blkcg_set_ioprio()` unconditionally while compiling out the feature when the configuration option is disabled.

## Important APIs/Data Structures
The only public API is `blkcg_set_ioprio(struct bio *bio)`. When `CONFIG_BLK_CGROUP_IOPRIO` is enabled, the header declares the real function implemented in `blk-ioprio.c`. Otherwise it provides a no-op inline stub. The file contains only forward declarations for `struct request_queue` and `struct bio`; it does not define private storage.

## Control Flow
There is no runtime control flow in the header itself beyond conditional compilation. Callers include the header, invoke `blkcg_set_ioprio()`, and either reach the cgroup policy logic or compile down to an empty inline depending on configuration.

## Dependencies
The header depends on Kconfig visibility through `<linux/kconfig.h>` and on a matching out-of-line implementation when `CONFIG_BLK_CGROUP_IOPRIO` is set. It also assumes that callers only need the forward-declared `struct bio` type at this layer.

## Integration Points
This header is the coupling point between generic submit-side code and the optional blkcg priority controller. It hides the configuration split so callers do not need their own `#ifdef CONFIG_BLK_CGROUP_IOPRIO` blocks.

## Risks
The main risk is interface drift: if the implementation changes signature or semantics, this header must stay in lockstep. Because the disabled-case stub is empty, feature loss is silent at runtime, so debugging priority behavior requires awareness of the configuration state.

## Test/Build Signals
Build signals are straightforward: callers should compile cleanly in both enabled and disabled configurations, with no unresolved symbols in the enabled case. A useful runtime signal is that systems built without the config show unchanged bio priorities even if callers invoke the helper.
