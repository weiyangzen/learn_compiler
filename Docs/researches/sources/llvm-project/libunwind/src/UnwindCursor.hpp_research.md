# Research: sources/llvm-project/libunwind/src/UnwindCursor.hpp

## Purpose

This header defines libunwind's cursor abstraction: the object stored inside `unw_cursor_t` that owns register state, selected unwind metadata, and the logic for stepping from one frame to its caller. It supports multiple unwind formats, including DWARF CFI, compact unwind, ARM EHABI, Windows SEH, AIX traceback tables, and signal-return fallbacks.

## Important APIs/Data Structures

- `AbstractUnwindCursor` is the virtual interface used by C entry points for register access, stepping, proc-info retrieval, function-name lookup, jumping to restored context, and optional platform hooks.
- `template <typename A, typename R> class UnwindCursor` is the concrete cursor parameterized by address-space and register-set implementations.
- `DwarfFDECache` caches dynamically found FDEs by image and PC range and supports registration/removal callbacks.
- Compact-unwind helper classes such as `UnwindSectionHeader`, `UnwindSectionIndexArray`, page array wrappers, and LSDA array wrappers decode Mach-O compact unwind tables.
- `EHABISectionIterator` and `getInfoFromEHABISection()` search ARM exidx/extab data and populate `unw_proc_info_t`.
- `getInfoFromDwarfSection()`, `getInfoFromCompactEncodingSection()`, `getInfoFromSEH()`, and `getInfoFromTBTable()` populate `_info` from the relevant platform metadata.
- `setInfoBasedOnIPRegister()` is the central metadata-selection routine for the current PC.
- `step()` applies the selected unwind method, updates register state, and refreshes metadata for the caller frame.

## Control Flow

A cursor is initialized from a captured context or platform context, copies register state into its register object, and calls `setInfoBasedOnIPRegister()` to resolve unwind information for the current IP.

`setInfoBasedOnIPRegister()` normalizes the PC, handles return-address adjustment, accounts for signal frames, asks the address space for unwind sections, and then tries supported metadata sources in priority order. Compact unwind is consulted first when present and can defer to DWARF. SEH, AIX traceback tables, DWARF, and ARM EHABI are tried according to build flags. If static metadata fails, dynamically registered FDEs and platform-specific FDE lookup are attempted. Finally, signal-return trampoline detection may synthesize unwind info. If all paths fail, `_unwindInfoMissing` marks the cursor as unable to step.

`step()` returns end-of-stack when unwind info is missing. Otherwise it dispatches to signal-return restoration or the active metadata stepping implementation, then refreshes `_info` based on the new IP. Public methods such as `getInfo()`, `getFunctionName()`, `getReg()`, and `setReg()` expose the cursor state to the C ABI wrappers and personality routines.

## Dependencies

The header depends on many libunwind internals through included configuration and register/address-space types. It uses `libunwind.h`, platform unwind record definitions, DWARF parsers, compact unwind constants, Windows SEH structures, AIX traceback table structures, and target-specific `Registers_*` classes.

Build-time feature macros drive most behavior: `_LIBUNWIND_SUPPORT_DWARF_UNWIND`, `_LIBUNWIND_SUPPORT_COMPACT_UNWIND`, `_LIBUNWIND_ARM_EHABI`, `_LIBUNWIND_SUPPORT_SEH_UNWIND`, `_LIBUNWIND_SUPPORT_TBTAB_UNWIND`, Linux/Haiku signal-return checks, AArch64 pointer authentication, CET/GCS shadow stack support, and many target architecture macros.

## Integration Points

All Level 1 implementations interact with cursors through functions such as `__unw_init_local`, `__unw_step`, `__unw_step_stage2`, `__unw_get_proc_info`, `__unw_get_reg`, `__unw_set_reg`, `__unw_resume`, and `__unw_get_proc_name`. `Unwind-EHABI.cpp` consumes EHABI proc info and VRS-backed register access. `Unwind-seh.cpp` uses the SEH dispatcher context stored in the cursor. GCC extension APIs rely on cursor lookups for backtracing, FDE discovery, and enclosing-function queries.

The address-space abstraction is the integration point with loaded images, unwind sections, symbol names, dynamic FDEs, and remote/local memory reads.

## Risks

This is a high-risk central component. Small PC adjustment differences can select the wrong unwind row. Multiple unwind formats have different precedence rules, and compact unwind can deliberately redirect to DWARF. Direct memory reads in signal-return detection and frame restoration must avoid invalid addresses where possible.

The cursor must fit inside `unw_cursor_t`; static assertions guard size and alignment. Target-specific branches encode ABI details for register numbers, packed SEH records, ARM EHABI table formats, AIX traceback layouts, pointer authentication, and shadow-stack support. Any mismatch with compiler-generated unwind metadata can produce incorrect stack walks or bad landing-pad transfers.

## Test/Build Signals

Validation should include ordinary backtraces, exception propagation, forced unwinds, dynamic FDE registration, compact-unwind fallback to DWARF, ARM EHABI table lookup, Windows SEH unwinding, AIX traceback table unwinding, and signal-handler unwinding on supported Linux/Haiku architectures. Build signals include successful compilation across each target macro combination and assertions that `UnwindCursor` fits in `unw_cursor_t`.
