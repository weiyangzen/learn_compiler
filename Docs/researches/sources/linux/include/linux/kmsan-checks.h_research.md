# Research: sources/linux/include/linux/kmsan-checks.h

## Purpose
This header provides targeted KMSAN annotations for poisoning, unpoisoning, checking, and metadata propagation around memory operations that instrumentation cannot infer automatically.

## Important APIs/Data Structures
When `CONFIG_KMSAN` is enabled, APIs are `kmsan_poison_memory()`, `kmsan_unpoison_memory()`, `kmsan_check_memory()`, `kmsan_copy_to_user()`, and `kmsan_memmove()`. Disabled builds provide no-op inline replacements.

## Control Flow
Subsystems call poison/unpoison to change initialization state, check before exposing data, and propagate metadata after uninstrumented copies. `kmsan_copy_to_user()` distinguishes true user copies from compat paths targeting kernel memory.

## Dependencies
It depends on Linux types, GFP flags, user pointer annotations, and `CONFIG_KMSAN`.

## Integration Points
The header is included by KMSAN core APIs and by subsystems with custom allocation, copy, or user-transfer behavior.

## Risks
Forgetting a check before user exposure can miss uninitialized memory leaks. Incorrect unpoisoning can hide real bugs. Disabled builds make annotations disappear, so code must not rely on side effects beyond sanitizer metadata.

## Test/Build Signals
KMSAN-enabled tests should trigger reports for poisoned reads, verify unpoisoned ranges are quiet, validate metadata propagation through uninstrumented memmove, and check user-copy leak detection.
