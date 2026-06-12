# Research: sources/llvm-project/libc/include/llvm-libc-macros/sys-queue-macros.h

## Purpose

`sources/llvm-project/libc/include/llvm-libc-macros/sys-queue-macros.h` provides portable macro definitions for BSD queue/list intrusive-container macros.

## Important APIs and Data Structures

Important macros exported or controlled here include `QUEUE_TYPEOF`, `SLIST_HEAD`, `SLIST_CLASS_HEAD`, `SLIST_HEAD_INITIALIZER`, `SLIST_ENTRY`, `SLIST_CLASS_ENTRY`, `SLIST_EMPTY`, `SLIST_FIRST`, `SLIST_NEXT`, `SLIST_FOREACH`, `SLIST_FOREACH_FROM`, `SLIST_FOREACH_SAFE`, `SLIST_FOREACH_FROM_SAFE`, `SLIST_CONCAT`, `SLIST_INIT`, `SLIST_INSERT_AFTER`, `SLIST_INSERT_HEAD`, `SLIST_REMOVE`, `SLIST_REMOVE_AFTER`, `SLIST_REMOVE_HEAD`, `SLIST_SWAP`, `STAILQ_HEAD`, `STAILQ_CLASS_HEAD`, `STAILQ_HEAD_INITIALIZER`, and 19 more.

## Control Flow

The header is consumed through normal preprocessing: include guards prevent duplicate definitions, conditional blocks select target-specific values, and public headers include this macro bundle through HdrGen metadata.

## Dependencies

Direct includes are `containerof-macro.h`, `null-macro.h`. Conditional compilation keys visible in the file include `__cplusplus`.

## Integration Points

HdrGen YAML specs and public headers include this file to expose standard/POSIX constants without duplicating values in every generated header. Platform subdirectories override or fill in the generic wrappers for the selected target OS.

## Risks

Macro values are ABI-visible and often must match compiler builtins, Linux UAPI values, POSIX constants, or UEFI calling conventions exactly. Function-like macros also risk double evaluation or type assumptions if changed casually.

## Test/Build Signals

Build signals are successful preprocessing on supported targets and absence of duplicate macro redefinition warnings. Test signals include compile-time assertions for representative values, public-header include tests, and platform matrix builds for conditional branches.
