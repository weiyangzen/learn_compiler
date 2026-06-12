# Research: sources/libunwind/src/unwind/unwind-internal.h

## Purpose
This internal header defines the shared `_Unwind_Context` representation and the phase-2 unwind helper used by multiple public `_Unwind_*` entry points.

## Important APIs/Data Structures
Exports/labels: `_Unwind_Phase2`. Direct includes: `unwind.h`, `stdlib.h`, `libunwind.h`, and `libunwind_i.h`. Notable macros: `unwind_internal_h`, `UNW_LOCAL_ONLY`, `_U_VERSION`, and `_Unwind_InitContext`. Core unwind structures: `_Unwind_Context`, `_Unwind_Exception`, `_Unwind_Personality_Fn`, and `unw_proc_info_t`.

## Control Flow
The `_Unwind_InitContext` macro snapshots the current machine context, while `_Unwind_Phase2` loops frame-by-frame with `unw_step`, invokes an optional stop callback, queries procedure metadata, and either resumes at a handler or fails hard on malformed state.

## Dependencies
Source-level dependencies are `unwind.h`, `stdlib.h`, `libunwind.h`, and `libunwind_i.h`. It also depends on core libunwind cursor and accessor APIs.

## Integration Points
Downstream callers bind to `_Unwind_Phase2`. Resume paths hand control back to the target resume backend once the cursor has been positioned. Exception-handling integration happens through per-frame procedure info and personality handlers. Build flags select whether the translation unit participates in local-only or full local/remote builds.

## Risks
Some exceptional states deliberately abort, so misuse can terminate the process rather than report a recoverable error.

## Test/Build Signals
Conditional compilation around `UNW_LOCAL_ONLY` indicates this file is exercised through local-backend build variants.
