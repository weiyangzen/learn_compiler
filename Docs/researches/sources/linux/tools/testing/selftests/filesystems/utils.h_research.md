# Research: sources/linux/tools/testing/selftests/filesystems/utils.h

## Purpose
Declares the shared filesystem selftest utility interface and provides a small inline helper for entering a user namespace with optional capability dropping.

## Important APIs/Data Structures
Exports namespace helpers, credential switching, capability dropping, PID wait, file write, and mount-id lookup APIs. `switch_userns()` wraps `setns()`, `switch_ids()`, and `caps_down()`.

## Control Flow
Callers include this header, obtain or receive a user namespace fd, and call `switch_userns()` to enter it and normalize uid/gid state. Failure short-circuits at the first failed syscall/helper.

## Dependencies
Requires GNU extensions, Linux types, scheduler namespace constants, libcap types, syscall headers, and standard C library includes.

## Integration Points
This is the public contract for `utils.c` and is intended for filesystem selftests that compose namespace and credential setup into their fixtures.

## Risks
Inline `switch_userns()` collapses detailed errors to boolean false, so callers must provide their own diagnostics if needed. Libcap availability affects compilation.

## Test/Build Signals
Compilation confirms the declaration set matches `utils.c`; runtime success is visible through callers that successfully set up namespaces and mount state.
