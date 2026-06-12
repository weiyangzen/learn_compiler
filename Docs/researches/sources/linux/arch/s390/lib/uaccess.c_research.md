# Research: sources/linux/arch/s390/lib/uaccess.c

## Purpose
This file implements keyed user-memory compare-and-exchange helpers for s390, allowing atomic updates against user pages with an explicit storage key.

## Important APIs/Data Structures
The internal worker is `__cmpxchg_key_small()`, which handles sub-word updates by reading a containing word, masking/merging the targeted bytes, and retrying compare-exchange loops. Exported entry points are `__cmpxchg_key1`, `__cmpxchg_key2`, `__cmpxchg_key4`, `__cmpxchg_key8`, and `__cmpxchg_key16`. Under `CONFIG_DEBUG_ENTRY`, `debug_user_asce()` validates expected control-register ASCE state on entry/exit.

## Control Flow
Each public helper normalizes alignment and masks as needed, then switches to the requested storage key with `spka`, performs the relevant atomic instruction (`cs`, `csg`, or `cdsg`), and restores the default key. Exception-table annotations convert user faults into error returns. The small-width helper retries up to `CMPXCHG_USER_KEY_MAX_LOOPS` if unrelated bits change under it.

## Dependencies
It depends on s390 exception-table machinery, control-register and storage-key support, user-access infrastructure, and kprobe annotations to keep these low-level helpers probe-safe.

## Integration Points
These exported symbols support keyed user-memory atomic operations elsewhere in the kernel. The local Makefile always includes this file and explicitly disables KASAN instrumentation for it because the alternate-address-space accesses would confuse generic sanitizers.

## Risks
This is low-level and fault-sensitive code. Risks include failing to restore the default key on all paths, subtle masking bugs in the sub-word helper, or incorrect exception-table coverage that turns user faults into crashes.

## Test/Build Signals
Build coverage is always-on for s390. Validation is mostly indirect through any subsystem using keyed atomics, plus debug-ASCE panics when `CONFIG_DEBUG_ENTRY` catches address-space corruption.
