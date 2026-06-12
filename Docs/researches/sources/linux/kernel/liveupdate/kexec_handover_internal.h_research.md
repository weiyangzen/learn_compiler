# Research: sources/linux/kernel/liveupdate/kexec_handover_internal.h

## Purpose
`kexec_handover_internal.h` defines private KHO interfaces shared by the main KHO implementation, optional debug code, and optional debugfs code.

## Important APIs and Data Structures
When debugfs is enabled, `struct kho_debugfs` stores a root directory, a subtree directory, and a list of FDT blob entries. Without debugfs it is an empty struct. The header declares `kho_scratch` and `kho_scratch_cnt`, debugfs helper functions, and `kho_scratch_overlap()`.

## Control Flow
The header provides compile-time branching. If `CONFIG_KEXEC_HANDOVER_DEBUGFS` is disabled, all debugfs helpers become no-op inline stubs. If `CONFIG_KEXEC_HANDOVER_DEBUG` is disabled, `kho_scratch_overlap()` becomes a false-returning inline stub.

## Dependencies
It includes `<linux/kexec_handover.h>`, list types, integer types, and conditionally `<linux/debugfs.h>`.

## Integration Points
`kexec_handover.c` includes this for debugfs setup, subtree blob publication, scratch overlap checking, and scratch globals. `kexec_handover_debug.c` and `kexec_handover_debugfs.c` implement the optional declarations.

## Risks
The stubbed behavior changes runtime validation: non-debug builds skip scratch-overlap checks entirely. Callers must not rely on debugfs helpers for correctness because they compile away when debugfs is disabled.

## Test/Build Signals
The important build signals are successful compilation in all four combinations of KHO debug and debugfs. Runtime signals are absence or presence of `/sys/kernel/debug/kho` and overlap WARNs only in debug-enabled builds.
