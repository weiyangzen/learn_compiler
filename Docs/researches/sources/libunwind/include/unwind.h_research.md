# Research: sources/libunwind/include/unwind.h

## Purpose
Exports libunwind's public `_Unwind_*` interface matching the C++ ABI and GNU extensions used for exception propagation, forced unwinding, backtracing, and low-level runtime interaction.

## Important APIs/Data Structures
- `_Unwind_Reason_Code` enumerates phase and termination outcomes such as `_URC_NO_REASON`, `_URC_HANDLER_FOUND`, and `_URC_INSTALL_CONTEXT`.
- `_Unwind_Action` bit flags include `_UA_SEARCH_PHASE`, `_UA_CLEANUP_PHASE`, `_UA_HANDLER_FRAME`, `_UA_FORCE_UNWIND`, and GNU-only `_UA_END_OF_STACK`.
- Opaque forward declarations: `struct _Unwind_Context`, `struct _Unwind_Exception`.
- Function-pointer types: `_Unwind_Exception_Cleanup_Fn`, `_Unwind_Stop_Fn`, and GNU `_Unwind_Trace_Fn`.
- `struct _Unwind_Exception` contains `exception_class`, cleanup callback, and private fields with 8-byte alignment requirements.
- Core exported APIs include `_Unwind_RaiseException`, `_Unwind_ForcedUnwind`, `_Unwind_Resume`, `_Unwind_DeleteException`, register/IP getters and setters, LSDA/region queries, and GNU extensions such as `_Unwind_Backtrace`, `_Unwind_GetCFA`, and `_Unwind_FindEnclosingFunction`.

## Control Flow
- Language runtimes call `_Unwind_RaiseException` for phase-1/phase-2 unwinding.
- Forced-unwind callers provide an `_Unwind_Stop_Fn` callback that is invoked frame by frame.
- GNU backtracing uses `_Unwind_Backtrace` with `_Unwind_Trace_Fn` callbacks and stops when the callback returns a non-`_URC_NO_REASON` code.
- Resume paths choose between continuing a forced unwind or rethrowing through `_Unwind_Resume_or_Rethrow`.

## Dependencies
- Includes `<stdint.h>` and `<stdalign.h>`.
- Wrapped in `extern "C"` for C++ consumers.
- GNU extensions are gated behind `_GNU_SOURCE`.

## Integration Points
- This is the public contract consumed by C++ runtimes, language exception machinery, and backtrace facilities.
- The private fields of `_Unwind_Exception` are reserved for the unwind implementation and ABI interoperability.

## Risks
- ABI layout is strict: the comment explicitly requires 64-bit `exception_class` and double-word alignment even on 32-bit systems.
- Public function signatures must remain stable for compiler/runtime interoperability.
- GNU-only APIs change the visible surface based on feature macros, so mismatched compilation units can see different interfaces.

## Test/Build Signals
- Build signal: C and C++ consumers can include the header cleanly with or without `_GNU_SOURCE`.
- Runtime signal: exception propagation, forced unwind, and backtrace behavior interoperate correctly with the expected C++ ABI semantics.
