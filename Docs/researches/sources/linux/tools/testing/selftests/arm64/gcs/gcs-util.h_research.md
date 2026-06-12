# Research: sources/linux/tools/testing/selftests/arm64/gcs/gcs-util.h

## Purpose
Shared constants and inline assembly helpers for arm64 Guarded Control Stack selftests.

## Important APIs/Data Structures
Defines fallback syscall numbers `__NR_map_shadow_stack` and `__NR_prctl`, note type `NT_ARM_GCS`, prctl command numbers, mode bits `PR_SHADOW_STACK_ENABLE`, `WRITE`, `PUSH`, mapping flags `SHADOW_STACK_SET_TOKEN` and `MARKER`, GCS cap token masks, and `GCS_CAP(x)`. Inline helpers read `GCSPR_EL0`, execute `GCSSS1`/`GCSSS2` stack switch operations, and query `chkfeat_gcs()`.

## Control Flow
No top-level flow. Inline functions emit single-purpose system register or system instructions for callers.

## Dependencies
Depends on arm64 inline assembly and the GCS architecture. The constants mirror kernel UAPI values for systems whose headers may not yet define them.

## Integration Points
Included by `basic-gcs.c`, `gcs-locking.c`, and `libc-gcs.c`. It centralizes GCS UAPI compatibility for the test directory.

## Risks
Hard-coded UAPI numbers must remain aligned with the kernel. The comment spelling for marker is wrong but harmless. Inline GCS instructions must only execute after feature checks or in tests that intentionally validate traps.

## Test/Build Signals
Build success validates syntax. Runtime behavior is covered by all GCS C tests.
