# Research: sources/llvm-project/libcxxabi/src/cxa_personality.cpp

## Purpose

`cxa_personality.cpp` implements libc++abi's C++ exception personality routines and related helpers. These functions are called by unwind libraries, not normal user code, to decide whether each stack frame has a handler or cleanup for the active exception and to install the landing-pad context when one is selected.

The file covers the Itanium C++ ABI exception handling model, with platform-specific variants for DWARF unwinding, SJLJ/Wasm tables, Windows SEH dispatch, ARM EHABI, AIX data-relative encodings, and pointer-authenticated targets.

## Important APIs/Data Structures

- DWARF pointer encoding constants such as `DW_EH_PE_absptr`, `DW_EH_PE_uleb128`, `DW_EH_PE_pcrel`, `DW_EH_PE_datarel`, `DW_EH_PE_indirect`, and `DW_EH_PE_omit`.
- `readULEB128`, `readSLEB128`, and `readEncodedPointer`: decode LSDA and action-table data while advancing byte pointers.
- `get_shim_type_info`: resolves a type table index to `__shim_type_info`, with an ARM EHABI-specific implementation.
- `exception_spec_can_catch`: evaluates legacy exception-specification action entries against a thrown exception type.
- `get_thrown_object_ptr`: maps an unwind header to the thrown object, including dependent exceptions.
- `scan_results`: caches the selected action record, LSDA pointer, landing pad, adjusted pointer, type/action index, and unwind reason.
- `scan_eh_tab`: parses LSDA, call-site tables, and action records to find catch handlers, exception specs, or cleanups.
- `set_registers`: writes the exception object and selector to unwind return registers and sets the instruction pointer to the landing pad.
- `__gxx_personality_v0`, `__gxx_personality_sj0`, `__gxx_personality_wasm0`, `__zos_cxx_personality_v2`, `__gxx_personality_seh0`, and ARM EHABI's `__gxx_personality_v0`: platform entry points.
- `__cxa_call_unexpected`: handles dynamic exception-specification violations by invoking `unexpected` and possibly converting to `std::bad_exception`.

## Control Flow

The main DWARF-style personality entry validates its version and inputs, determines whether the exception class belongs to libc++abi, and then follows the unwind action flags.

In phase 1 (`_UA_SEARCH_PHASE`), it calls `scan_eh_tab` to find a handler that can stop unwinding. For native exceptions, it stores the scan result in `__cxa_exception` fields such as `handlerSwitchValue`, `actionRecord`, `languageSpecificData`, `catchTemp`, and `adjustedPtr`.

In phase 2 (`_UA_CLEANUP_PHASE`), a native handler frame reloads the cached phase-1 result, sets registers, and returns `_URC_INSTALL_CONTEXT`. Other phase-2 frames rescan for cleanups or, for foreign exceptions, reconstruct the handler result because foreign headers cannot store libc++abi state.

`scan_eh_tab` parses the LSDA header, finds the call-site entry covering the current IP, resolves the landing pad, and then walks action records. Positive type indices represent catch clauses, negative indices represent exception specifications, and zero represents cleanup. It returns `_URC_HANDLER_FOUND`, `_URC_CONTINUE_UNWIND`, or a fatal phase error depending on the active unwind phase and action match.

The ARM EHABI path uses `_Unwind_State`, barrier-cache fields, `continue_unwind`, and `__cxa_begin_cleanup` instead of the normal two-argument DWARF personality protocol, but it reuses the same scan concept.

`__cxa_call_unexpected` begins a catch for the violating exception, invokes the saved unexpected handler, and if a new exception is thrown, checks whether it or `std::bad_exception` satisfies the original exception specification. If recovery is impossible, it terminates with the saved terminate handler.

## Dependencies

- Standard headers: `<assert.h>`, `<stdlib.h>`, `<string.h>`, and `<typeinfo>`.
- libc++abi internals: `__cxxabi_config.h`, `cxa_exception.h`, `cxa_handlers.h`, and `private_typeinfo.h`.
- Unwind APIs and types used through `_Unwind_Exception`, `_Unwind_Context`, `_Unwind_Action`, `_Unwind_Reason_Code`, `_Unwind_GetLanguageSpecificData`, `_Unwind_GetIP`, `_Unwind_GetRegionStart`, `_Unwind_SetGR`, and `_Unwind_SetIP`.
- Pointer authentication support depends on compiler `ptrauth` features and `libunwind.h`.
- Windows SEH support depends on `windows.h`, `winnt.h`, and `_GCC_specific_handler`.
- ARM EHABI support depends on `__gnu_unwind_frame` and ARM-specific unwind state/register conventions.
- AIX integration may include `aix_state_tab_eh.inc`.

## Integration Points

The compiler emits references to the personality symbol for functions with exception handling. The unwinder calls this file's personality routine during phase 1 and phase 2 of unwinding.

The implementation reads compiler-emitted LSDA tables and typeinfo records, then cooperates with `cxa_exception.cpp` data in `__cxa_exception` and `__cxa_dependent_exception`. It also calls catch/cleanup helpers such as `__cxa_begin_catch`, `__cxa_end_catch`, `__cxa_begin_cleanup`, and global state access through `__cxa_get_globals_fast`.

Landing pads receive the unwind exception pointer and selector through ABI-defined registers. Type matching is delegated to `__shim_type_info::can_catch`, which ties this code to libc++abi's private RTTI matching implementation.

## Risks

- LSDA decoding is byte-level and trusts compiler-emitted table structure; corrupted tables or bad encodings can terminate or abort.
- The phase/action flag combinations must match unwinder contracts. Invalid combinations return fatal phase errors or terminate.
- Foreign exceptions cannot be modified, so handler state must be recovered by rescanning; this increases the risk of mismatch if phase assumptions are violated.
- Pointer-authenticated platforms require careful re-signing between cached landing-pad storage and runtime installation.
- Exception-specification handling is legacy but subtle, especially when `unexpected` throws a replacement exception and the catch stack must be repaired.
- Platform-specific paths diverge significantly, so changes in shared scanning logic can affect DWARF, SJLJ/Wasm, ARM EHABI, SEH, and AIX differently.

## Test/Build Signals

Important build signals include successful compilation under normal DWARF, `__USING_SJLJ_EXCEPTIONS__`, `__WASM_EXCEPTIONS__`, `__SEH__`, `_LIBCXXABI_ARM_EHABI`, `_AIX`, and pointer-authenticated configurations.

Behavioral tests should cover typed catches, `catch (...)`, cleanup-only frames, rethrows or dependent exceptions, foreign exceptions, forced unwinding, no-LSDA frames, dynamic exception specifications, and `unexpected` conversion to `std::bad_exception`.

Low-level ABI tests should verify that phase-1 cached values are reused in phase 2, landing pads are installed with the expected selector and exception pointer, and invalid LSDA/action combinations fail through the expected fatal or terminate paths.
