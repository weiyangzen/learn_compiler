# Research: sources/llvm-project/libunwind/src/UnwindLevel1-gcc-ext.c

## Purpose

This file implements GCC extension APIs for the C++ ABI exception handling Level 1 surface when `_LIBUNWIND_BUILD_ZERO_COST_APIS` is enabled. These functions supplement the core `_Unwind_RaiseException` and `_Unwind_Resume` path with rethrow dispatch, backtracing, FDE lookup, CFA/IP helpers, and dynamic frame registration hooks.

## Important APIs/Data Structures

- `_Unwind_Resume_or_Rethrow()` decides whether an exception should be raised again as a rethrow or resumed as an in-progress forced/cleanup unwind.
- `_Unwind_Backtrace()` walks frames and invokes a user callback for each frame.
- `_Unwind_FindEnclosingFunction()` creates a cursor for a supplied PC and returns the containing function start.
- `_Unwind_Find_FDE()` returns DWARF FDE information and fills `struct dwarf_eh_bases`.
- `_Unwind_GetCFA()` returns the current stack pointer as the call frame area.
- `_Unwind_GetIPInfo()` returns IP and reports whether the IP is before the current instruction, using signal-frame detection.
- `__register_frame()` and `__deregister_frame()` add and remove dynamically generated FDEs when DWARF unwinding is supported.
- The `__register_frame_info*` and `__deregister_frame_info*` functions are optional compatibility no-ops under `_LIBUNWIND_SUPPORT_FRAME_APIS`.

## Control Flow

`_Unwind_Resume_or_Rethrow()` inspects the ABI-specific private slot selected by `PRIVATE_1`. If it is zero, the exception is treated as a rethrow and `_Unwind_RaiseException()` is called. Otherwise `_Unwind_Resume()` continues the existing unwind and should not return.

`_Unwind_Backtrace()` initializes a local cursor, then repeatedly advances it and calls the callback. On ARM EHABI it creates a mock `_Unwind_Exception`, fills its EHABI cache from proc info, and asks the frame personality to virtually unwind instead of directly stepping in the generic way.

FDE and enclosing-function helpers initialize a cursor, overwrite its IP with the requested PC, and query proc info. Dynamic registration functions forward FDE addresses to libunwind's dynamic FDE cache.

## Dependencies

The file includes `config.h`, `libunwind_ext.h`, `libunwind.h`, `Unwind-EHABI.h`, and `unwind.h`. It depends on cursor APIs for context capture, stepping, register access, proc info, function names, signal-frame detection, and dynamic FDE registration/removal.

The private exception field is selected differently for SEH, ARM EHABI, and generic Itanium layouts. AIX-specific branches use traceback table data and `unw_get_data_rel_base()`.

## Integration Points

These APIs are called by C++ ABI runtimes, tools, language runtimes, JITs, and libraries expecting GCC-compatible unwind extensions. `_Unwind_Backtrace()` is a public stack-walking API. `__register_frame()` and `__deregister_frame()` integrate JIT-generated DWARF unwind metadata with the cursor's FDE discovery path.

The file shares behavior with `UnwindLevel1.c`, `Unwind-EHABI.cpp`, and `Unwind-seh.cpp` through the common `_Unwind_Exception` private-field conventions and cursor operations.

## Risks

Several APIs are compatibility shims with intentionally limited behavior. `_Unwind_GetDataRelBase()` only works on AIX and aborts elsewhere; `_Unwind_GetTextRelBase()` aborts. `_Unwind_Find_FDE()` assumes `__unw_get_proc_info()` succeeds and uses fields from the result directly.

Backtrace behavior differs on ARM EHABI because personalities perform virtual unwinding. Callback results stop traversal immediately, so callers must handle partial traces. Dynamic FDE registration must be synchronized with generated code lifetime to avoid stale unwind metadata.

## Test/Build Signals

Useful tests include `_Unwind_Backtrace()` traversal, early callback termination, `_Unwind_FindEnclosingFunction()` on valid and invalid PCs, JIT-style `__register_frame()`/`__deregister_frame()`, `_Unwind_GetIPInfo()` on signal and non-signal frames, and `_Unwind_Resume_or_Rethrow()` for rethrow versus forced unwind. Build signals include zero-cost API builds across generic, SEH, ARM EHABI, AIX, and DWARF feature combinations.
