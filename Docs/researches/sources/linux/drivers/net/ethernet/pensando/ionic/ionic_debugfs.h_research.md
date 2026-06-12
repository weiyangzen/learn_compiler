# Research: sources/linux/drivers/net/ethernet/pensando/ionic/ionic_debugfs.h

## Purpose
`ionic_debugfs.h` declares the Ionic debugfs lifecycle API and provides no-op inline stubs when debugfs support is disabled.

## Important APIs/Data Structures
When `CONFIG_DEBUG_FS` is enabled, the header declares create/destroy functions for the root, add/delete functions for devices and LIFs, identity/sizing add helpers, and add/delete functions for queue-completion-queue (`ionic_qcq`) entries. When disabled, identical function names are defined as empty static inline functions.

## Control Flow
Callers can invoke debugfs helpers unconditionally. The preprocessor selects real implementations from `ionic_debugfs.c` or no-op stubs, preserving the same driver lifecycle sequence regardless of kernel configuration.

## Dependencies
The header includes `<linux/debugfs.h>` and references `struct ionic`, `struct ionic_lif`, and `struct ionic_qcq` as pointer types. Full definitions are supplied by implementation files including Ionic core/LIF headers.

## Integration Points
PCI setup/remove, reset paths, LIF lifecycle, and queue allocation code use this header for debugfs calls without local `#ifdef CONFIG_DEBUG_FS` checks.

## Risks
The stub API can hide missing debugfs coverage during non-debug builds, so debugfs-specific regressions need a debugfs-enabled build. The real implementation assumes backing objects remain alive while files are visible; callers still own teardown order.

## Test/Build Signals
Build both with and without `CONFIG_DEBUG_FS`. The enabled build should link against real functions and expose debugfs entries, while the disabled build should have no unresolved references and no debugfs side effects.
