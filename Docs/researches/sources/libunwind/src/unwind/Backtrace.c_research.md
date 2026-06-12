# Research: sources/libunwind/src/unwind/Backtrace.c

## Purpose
This file implements the public GCC `_Unwind_*` entry point `_Unwind_Backtrace` or a closely related helper, bridging language-level exception APIs onto libunwind cursors.

## Important APIs/Data Structures
Exports/labels: `_Unwind_Backtrace`. Direct includes: `unwind-internal.h`. Core unwind structures: `_Unwind_Context`, and `unw_context_t`.

## Control Flow
The implementation runs an explicit unwind loop: initialize a local cursor, advance with `unw_step`, inspect per-frame metadata or registers, and translate libunwind return codes into the corresponding `_Unwind_Reason_Code`.

## Dependencies
Source-level dependencies are `unwind-internal.h`. It also depends on core libunwind cursor and accessor APIs.

## Integration Points
Downstream callers bind to `_Unwind_Backtrace`. The file exposes alias symbols so GCC/libgcc-compatible names resolve to the same implementation.

## Risks
The main risk is tight coupling to adjacent libunwind internals and target ABI details rather than standalone algorithmic complexity.

## Test/Build Signals
Alias definitions indicate symbol-level compatibility is part of the expected build result.
