# Research: sources/llvm-project/libunwind/src/UnwindLevel1.c

## Purpose

This file implements the generic Itanium C++ ABI Exception Handling Level 1 APIs using libunwind. It is active for zero-cost non-EHABI, non-SJLJ, non-wasm builds, with most logic skipped when SEH support supplies its own implementation. It drives normal two-phase unwinding, forced unwinding, cleanup dispatch, landing-pad installation, and personality-facing register/LSDA helpers.

## Important APIs/Data Structures

- `_Unwind_RaiseException()` starts normal exception propagation by running search phase followed by cleanup phase.
- `_Unwind_Resume()` continues an unwind after a cleanup landing pad calls back into the runtime.
- `_Unwind_ForcedUnwind()` performs forced unwinding with a user-supplied stop function.
- `_Unwind_GetLanguageSpecificData()`, `_Unwind_GetRegionStart()`, `_Unwind_GetGR()`, `_Unwind_SetGR()`, `_Unwind_GetIP()`, and `_Unwind_SetIP()` expose the context operations used by language personalities.
- `_Unwind_DeleteException()` invokes the exception cleanup callback for caught foreign exceptions.
- `unwind_phase1()`, `unwind_phase2()`, and `unwind_phase2_forced()` are the internal state machines.
- `get_handler_function()` safely reconstructs a personality function pointer from `unw_proc_info_t::handler`, including pointer-authentication constraints.
- `__unw_phase2_resume` abstracts final context transfer and shadow-stack handling for CET/GCS targets.

## Control Flow

`_Unwind_RaiseException()` captures the current machine context, clears `exception_object->private_1` and `private_2`, calls `unwind_phase1()` to find a handler frame, and then calls `unwind_phase2()` to run cleanups and transfer control to the landing pad.

`unwind_phase1()` initializes a cursor and repeatedly steps past the raise frame. For each frame it gets proc info, calls the personality with `_UA_SEARCH_PHASE` when a handler exists, and records the handler frame stack pointer in `private_2` on `_URC_HANDLER_FOUND`.

`unwind_phase2()` restarts from the original context, steps with `__unw_step_stage2()`, validates optional shadow-stack return addresses, calls personalities with `_UA_CLEANUP_PHASE` and possibly `_UA_HANDLER_FRAME`, and transfers to a landing pad on `_URC_INSTALL_CONTEXT` via `__unw_phase2_resume()`.

`unwind_phase2_forced()` performs cleanup-phase unwinding without phase 1. It calls the stop function at each frame, then calls personalities with `_UA_FORCE_UNWIND | _UA_CLEANUP_PHASE`; end of stack triggers one final stop callback with `_UA_END_OF_STACK`.

## Dependencies

The file depends on `config.h`, `libunwind.h`, `libunwind_ext.h`, `shadow_stack_unwind.h`, and `unwind.h`, plus standard C headers. It relies heavily on cursor APIs such as `__unw_getcontext`, `__unw_init_local`, `__unw_step`, `__unw_step_stage2`, `__unw_get_proc_info`, `__unw_get_reg`, `__unw_set_reg`, and `__unw_resume_with_frames_walked`.

Feature gates exclude ARM EHABI, SJLJ exceptions, wasm, and most SEH builds. CET/GCS branches use target-specific inline assembly and shadow-stack helpers.

## Integration Points

The C++ ABI runtime calls `_Unwind_RaiseException()` from throw paths and `_Unwind_Resume()` from generated cleanup landing pads. Language personalities consume `_Unwind_Get*` and `_Unwind_Set*` APIs and report handler/cleanup decisions. `UnwindCursor.hpp` supplies the proc info, LSDA, personality pointer, and register state used here.

The exception object's private fields coordinate normal versus forced unwinds: `private_1` stores a stop function for forced unwinds, and `private_2` stores either the handler-frame SP or stop parameter depending on mode.

## Risks

The two-phase protocol depends on phase 2 reaching the same frame found by phase 1. If a personality reports `_URC_CONTINUE_UNWIND` at the recorded handler frame, the runtime aborts. Pointer authentication and shadow-stack handling are target-sensitive and must preserve exact control-transfer semantics.

Context APIs assume `context` is really a `unw_cursor_t *`. `_Unwind_GetLanguageSpecificData()` contains a debug check expecting LSDA to begin with `0xFF` unless traceback-table support is enabled. Forced unwinding calls arbitrary stop functions at each frame and treats any non-`_URC_NO_REASON` result as fatal phase 2 termination.

## Test/Build Signals

Useful validation includes normal throw/catch, destructor cleanup, rethrow through `_Unwind_Resume_or_Rethrow()` from the GCC extension file, forced unwind, uncaught exception end-of-stack, foreign exception cleanup, register/IP set-get operations from personalities, AArch64 authenticated unwinding, and CET/GCS shadow-stack builds. Build signals include successful compilation for non-EHABI, non-SJLJ, non-wasm, non-SEH zero-cost configurations and exported Itanium `_Unwind_*` symbols.
