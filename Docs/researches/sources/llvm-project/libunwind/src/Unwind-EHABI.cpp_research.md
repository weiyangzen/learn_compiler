# Research: sources/llvm-project/libunwind/src/Unwind-EHABI.cpp

## Purpose

This file implements ARM EHABI zero-cost exception unwinding for libunwind when `_LIBUNWIND_ARM_EHABI` is enabled. It supplies the ARM personality entry points `__aeabi_unwind_cpp_pr0`, `__aeabi_unwind_cpp_pr1`, and `__aeabi_unwind_cpp_pr2`, decodes and interprets ARM exception handling table entries, drives two-phase exception unwinding, and exposes ARM-specific virtual register set APIs.

It is the ARM EHABI counterpart to the generic Itanium Level 1 implementation. Instead of using `_Unwind_Action` personality calls directly, it follows EHABI state values, `_Unwind_Control_Block` caches, exception table records, and VRS operations.

## Important APIs/Data Structures

- `decode_eht_entry()` decodes an EHABI exception handling table entry into an opcode byte range, distinguishing generic model and compact model records.
- `_Unwind_VRS_Interpret()` interprets EHABI unwind bytecode and mutates the cursor's virtual register set through `_Unwind_VRS_Get`, `_Unwind_VRS_Set`, and `_Unwind_VRS_Pop`.
- `__aeabi_unwind_cpp_pr0`, `__aeabi_unwind_cpp_pr1`, and `__aeabi_unwind_cpp_pr2` are exported ARM EHABI personality routines; all delegate to `unwindOneFrame()`.
- `_Unwind_RaiseException`, `_Unwind_Resume`, `_Unwind_ForcedUnwind`, `_Unwind_DeleteException`, `_Unwind_GetLanguageSpecificData`, and `_Unwind_GetRegionStart` provide the public unwind ABI surface for ARM EHABI builds.
- `_Unwind_VRS_Set`, `_Unwind_VRS_Get`, and `_Unwind_VRS_Pop` are exported EHABI VRS register operations over core, VFP, WMMX, and pseudo register classes.
- `Descriptor` models EHABI scope descriptor formats and kinds. `ProcessDescriptors()` parses LSDA descriptors for compact model entries.
- `_Unwind_Exception` is used with ARM-specific fields such as `pr_cache`, `barrier_cache`, and `unwinder_cache` instead of the generic `private_1/private_2` storage.

## Control Flow

EHABI table processing starts with `decode_eht_entry()` and `_Unwind_VRS_Interpret()`. The interpreter walks EHABI opcodes byte by byte, updates SP, pops core or floating-point register groups, handles finish opcodes, and falls back to copying LR into IP if no opcode writes PC.

`unwind_phase1()` initializes a cursor from the supplied context, repeatedly obtains `unw_proc_info_t`, populates `exception_object->pr_cache`, and calls the frame personality with `_US_VIRTUAL_UNWIND_FRAME`. A handler result ends phase 1; continue results advance through personality-controlled virtual unwinding; failures are mapped to EHABI or fatal errors.

`unwind_phase2()` restarts from the original context, walks frames with EHABI state values, calls personality routines, preserves the installed PC in `unwinder_cache.reserved2` for later resume, and transfers control with `__unw_resume()` when the personality returns `_URC_INSTALL_CONTEXT`. Resume mode special-cases the frame after `_Unwind_Resume()` by restoring the saved installed PC.

`unwind_phase2_forced()` performs forced unwinding by invoking the stop function at each frame, then asking personalities to run cleanups with `_US_FORCE_UNWIND | _US_UNWIND_FRAME_STARTING`. At end of stack it calls the stop function with `_UA_END_OF_STACK`.

## Dependencies

The implementation depends on `Unwind-EHABI.h`, `config.h`, `libunwind.h`, `libunwind_ext.h`, and `unwind.h`. It relies on the cursor APIs `__unw_getcontext`, `__unw_init_local`, `__unw_get_proc_info`, `__unw_get_reg`, `__unw_set_reg`, `__unw_get_fpreg`, `__unw_set_fpreg`, `__unw_save_vfp_as_X`, `__unw_step`, and `__unw_resume`.

Build behavior is gated by `_LIBUNWIND_ARM_EHABI`. Optional branches include `__ARM_WMMX` for WMMX register classes and `__ARM_FEATURE_PAUTH` for return address authentication code handling.

## Integration Points

`UnwindCursor.hpp` discovers EHABI section data and installs the personality handler, LSDA, unwind table pointer, and flags consumed here. C++ runtime entry points call `_Unwind_RaiseException`, `_Unwind_Resume`, and `_Unwind_ForcedUnwind`, while language-specific personality logic calls `_Unwind_GetLanguageSpecificData`, `_Unwind_GetRegionStart`, and VRS helpers.

The file also provides `__gnu_unwind_frame()`, a GNU-facing helper that steps one cursor frame. EHABI personality routines call `_Unwind_VRS_Interpret()` to apply table bytecode to the cursor-backed VRS.

## Risks

EHABI bytecode decoding is sensitive to endianness, register-class bounds, and stack pointer arithmetic. Invalid descriptors can abort or return failure. Some descriptor handling is incomplete: cleanup and function descriptors are TODOs, type matching in catch descriptors aborts, and some phase-specific descriptor behavior is explicitly noted as unfinished.

The resume path relies on `unwinder_cache.reserved2` to recover the correct continuation IP. Mistakes here can resume at the wrong frame or repeatedly unwind the same cleanup. VRS pop logic also treats SP specially and reads stack memory directly, so malformed unwind metadata can corrupt register state or fail late.

## Test/Build Signals

This file is only compiled for ARM EHABI builds. Meaningful validation comes from ARM exception tests covering throw/catch, destructor cleanup, rethrow, forced unwind, LSDA lookup, compact and generic EHT entries, VFP register restoration, and malformed unwind tables. Build signals include successful compilation with `_LIBUNWIND_ARM_EHABI`, optional WMMX/PAuth feature combinations, and exported symbol checks for the `__aeabi_unwind_cpp_pr*` and VRS APIs.
