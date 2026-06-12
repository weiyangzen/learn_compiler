# Research: sources/llvm-project/libunwind/src/Unwind-seh.cpp

## Purpose

This file implements SEH-backed Itanium C++ exception unwinding for Windows targets when `_LIBUNWIND_SUPPORT_SEH_UNWIND` is enabled. It bridges libunwind's Itanium-style personality ABI to Windows structured exception handling using `RaiseException`, `RtlVirtualUnwind`, and `RtlUnwindEx`.

## Important APIs/Data Structures

- `_GCC_specific_handler()` is the common SEH handler entry for GCC/Itanium-style frames. It translates Windows exception records and dispatcher contexts into `_Unwind_Personality_Fn` calls.
- `__libunwind_seh_personality()` is the personality wrapper returned by cursor proc-info lookup for SEH-backed frames. It calls the real Windows language handler and maps SEH dispositions to `_Unwind_Reason_Code`.
- `_Unwind_RaiseException`, `_Unwind_Resume`, and `_Unwind_ForcedUnwind` expose the standard unwind entry points in terms of Windows exception machinery.
- `_Unwind_GetLanguageSpecificData` and `_Unwind_GetRegionStart` retrieve LSDA and function starts from `DISPATCHER_CONTEXT`.
- `STATUS_GCC_THROW` and `STATUS_GCC_UNWIND` are custom NTSTATUS values used to distinguish initial exception raising from collided unwind/landing-pad transfer.
- Local ARM and ARM64 nonvolatile register buffer unions fill gaps in some Windows header environments.

## Control Flow

`_Unwind_RaiseException()` clears the exception private storage and calls `RaiseException(STATUS_GCC_THROW, ...)`. Windows searches frames and invokes handlers such as `_GCC_specific_handler()`.

`_GCC_specific_handler()` first classifies the exception as libunwind-controlled throw, libunwind-controlled unwind, or foreign SEH. For libunwind throws it builds or reuses an unwind cursor, determines search or cleanup action from SEH flags, calls the Itanium personality, and reacts to its result. `_URC_HANDLER_FOUND` records the target frame and starts phase 2 with `RtlUnwindEx()`. `_URC_INSTALL_CONTEXT` captures landing-pad return values, changes the exception code to `STATUS_GCC_UNWIND`, and starts a collided unwind to the landing pad.

`__libunwind_seh_personality()` adapts cursor-driven unwinding to Windows language handlers. It builds an `EXCEPTION_RECORD`, ensures ARM/ARM64 nonvolatile registers are available in the dispatcher context, calls `LanguageHandler`, and maps `ExceptionContinueSearch` and the handler-execute disposition back to libunwind reason codes.

`_Unwind_Resume()` either continues forced unwinding or reconstructs the saved SEH state from `exception_object->private_[]` and calls `RtlUnwindEx()` again.

## Dependencies

The file depends on Windows headers `windef.h`, `excpt.h`, `winnt.h`, and `ntstatus.h`, plus `unwind.h`, `libunwind_ext.h`, and `UnwindCursor.hpp`. It assumes Windows runtime routines `RaiseException`, `RtlUnwindEx`, `RtlVirtualUnwind`, and `RtlLookupFunctionEntry` are available through the cursor.

Architecture-specific paths cover x86_64, ARM, and AArch64 register conventions for landing-pad parameters and context initialization.

## Integration Points

`UnwindCursor.hpp` provides `getDispatcherContext()` and `setDispatcherContext()`, stores SEH unwind metadata in `unw_proc_info_t`, and returns `__libunwind_seh_personality` as the handler when a Windows language handler is present. C++ ABI runtimes use this file's `_Unwind_*` exports exactly as they would use the generic Level 1 implementation.

The Windows language handler is still the source of platform-specific LSDA interpretation; this file mediates between that handler and the Itanium personality expected by libc++abi-style code.

## Risks

SEH bridging is fragile because it coordinates two exception models. Incorrect `ExceptionInformation` layout, target frame tracking, or register assignment can misroute landing pads. Foreign exceptions are deliberately ignored for cleanup because the target frame is unknown, which is a behavioral limitation.

The code uses magic disposition value `4` for handler execution and local header workarounds for nonvolatile registers. Architecture-specific register handling must stay aligned with Windows ABI changes and compiler-generated landing-pad expectations.

## Test/Build Signals

This file is compiled only with `_LIBUNWIND_SUPPORT_SEH_UNWIND`. Useful tests include Windows throw/catch, cleanup-only unwinding, rethrow, forced unwind, mixed SEH/Itanium frame traversal, x86_64 and ARM64 landing-pad register values, and symbol/export checks for `_GCC_specific_handler` and `_Unwind_*`. Build signals include successful compilation against both WinSDK and mingw-w64 headers.
