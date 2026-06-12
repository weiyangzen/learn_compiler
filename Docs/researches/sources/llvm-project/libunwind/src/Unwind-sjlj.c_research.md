# Research: sources/llvm-project/libunwind/src/Unwind-sjlj.c

## Purpose

This file implements setjmp/longjmp-based C++ exception handling when `_LIBUNWIND_BUILD_SJLJ_APIS` is enabled. Unlike zero-cost unwinding, functions that can catch or clean up explicitly register a stack-resident function context, and unwinding walks that linked list rather than discovering frame metadata from PC addresses.

## Important APIs/Data Structures

- `struct _Unwind_FunctionContext` is the per-frame registration record. It stores the previous context, landing-pad resume location, resume parameters, personality function, LSDA pointer, and a variable-length jump buffer.
- `_Unwind_SjLj_Register()` and `_Unwind_SjLj_Unregister()` maintain the per-thread linked stack of active SJLJ contexts.
- `_Unwind_SjLj_RaiseException`, `_Unwind_SjLj_Resume`, and `_Unwind_SjLj_Resume_or_Rethrow` are the SJLJ equivalents of the normal Level 1 exception entry points.
- `_Unwind_GetLanguageSpecificData`, `_Unwind_GetGR`, `_Unwind_SetGR`, `_Unwind_GetIP`, `_Unwind_SetIP`, `_Unwind_GetIPInfo`, `_Unwind_GetCFA`, `_Unwind_DeleteException`, `_Unwind_GetDataRelBase`, and `_Unwind_GetTextRelBase` expose the personality-facing context operations for SJLJ frames.
- `__Unwind_SjLj_GetTopOfFunctionStack()` and `__Unwind_SjLj_SetTopOfFunctionStack()` abstract thread-local storage, using Apple pthread direct keys where appropriate and C/GNU/MSVC TLS elsewhere.

## Control Flow

Registered functions form a LIFO chain in thread-local storage. `_Unwind_SjLj_RaiseException()` clears the exception private fields, runs `unwind_phase1()` to find a handler, then runs `unwind_phase2()` to execute cleanups and install the landing-pad context.

`unwind_phase1()` walks `_Unwind_FunctionContext` nodes and calls each personality with `_UA_SEARCH_PHASE`. A handler result stores the matching function context in `exception_object->private_2`.

`unwind_phase2()` walks from the current top context again, calls personalities with `_UA_CLEANUP_PHASE` and optionally `_UA_HANDLER_FRAME`, and on `_URC_INSTALL_CONTEXT` resets the top-of-stack pointer to the target context and transfers control with `__builtin_longjmp(c->jbuf, 1)`.

`unwind_phase2_forced()` invokes the supplied stop function for each context, then asks the personality to run forced-unwind cleanup. Resume dispatches between forced and normal cleanup based on `exception_object->private_1`.

## Dependencies

The file includes public `<unwind.h>` plus `config.h` and standard integer/boolean/stdlib headers. It depends on compiler support for `__builtin_longjmp` and thread-local storage. On Apple it depends on `<System/pthread_machdep.h>` and the direct pthread key used for SJLJ unwind state.

The VE target changes field widths for resume location and parameters to 64 bits to match target-specific SJLJ buffer sizing.

## Integration Points

Compiler-generated SJLJ code must allocate and initialize `_Unwind_FunctionContext`, call register/unregister at function boundaries, populate personality and LSDA fields, and provide a jump buffer layout compatible with the runtime's assumptions. Language personalities use the exported `_Unwind_Get*` and `_Unwind_Set*` APIs to inspect or modify the context.

The C++ ABI runtime calls `_Unwind_SjLj_*` entry points for SJLJ exception mode instead of the generic `_Unwind_*` zero-cost entry points.

## Risks

Correctness depends on every relevant function registering and unregistering in strict stack order. A missing unregister or corrupted `prev` link can break all subsequent unwinding on that thread. The jump buffer layout is target-sensitive; comments mention assumed slots for frame pointer, PC, and SP.

Several operations are deliberately unsupported for SJLJ, including meaningful region starts and text/data relative bases. `_Unwind_GetIP()` and `_Unwind_SetIP()` use a plus/minus one convention around `resumeLocation`, so off-by-one mistakes in compiler-generated metadata would affect handler matching.

## Test/Build Signals

This file is built only with `_LIBUNWIND_BUILD_SJLJ_APIS`. Useful tests include SJLJ throw/catch, cleanup-only propagation, rethrow, forced unwind, nested registrations, per-thread isolation, Apple TLS behavior, VE field sizing, and `_Unwind_GetCFA()` behavior from the jump buffer. Build signals include successful compilation with the configured TLS mechanism and exported SJLJ symbols.
