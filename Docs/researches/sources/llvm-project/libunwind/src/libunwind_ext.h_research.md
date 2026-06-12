# Research: sources/llvm-project/libunwind/src/libunwind_ext.h

## Purpose

`libunwind_ext.h` declares libunwind's internal and extension-facing C entry points beyond the public `<libunwind.h>` surface. It is the shared contract between C++ implementation files, assembly routines, language-runtime hooks, JIT/dynamic unwind registration, and platform-specific extensions.

## Important APIs and Data Structures

The header declares hidden `__unw_*` routines for context capture, cursor initialization, stepping, register access, resume, procedure names, signal-frame detection, error strings, DWARF cache iteration, dynamic FDE and `.eh_frame` section registration, and ARM EHABI decoding. It defines `UNW_STEP_SUCCESS` and `UNW_STEP_END`. On Apple it defines `struct unw_dynamic_unwind_sections` and the `unw_find_dynamic_unwind_sections` callback type with add/remove APIs.

## Control Flow

There is no executable control flow; preprocessor branches expose only the platform-relevant declarations. Apple dynamic-section APIs are declared only on Apple, AIX data-relative-base access only on AIX, ARM VFP save only on ARM, and EHABI decoder functions only for `_LIBUNWIND_ARM_EHABI`.

## Dependencies

The header includes `config.h`, `<libunwind.h>`, and `<unwind.h>`. It depends on ABI types such as `unw_cursor_t`, `unw_context_t`, `unw_word_t`, `_Unwind_Context`, and `_Unwind_Reason_Code`.

## Integration Points

`libunwind.cpp` implements most declarations, `UnwindRegistersSave.S` implements `__unw_getcontext`, and `UnwindRegistersRestore.S` implements resume targets below the cursor layer. External runtimes and platform support code can use dynamic FDE and Apple dynamic-unwind registration APIs.

## Risks

Declarations must preserve ABI names, linkage, and calling conventions. Adding a declaration without a matching implementation or weak alias can break links on selected targets. Dynamic unwind callbacks expose raw address ranges, so field semantics must remain stable.

## Test and Build Signals

Signals include successful linking of all libunwind tests against hidden/public aliases, dynamic frame registration users, Apple builds with dynamic callback support, AIX builds using `unw_get_data_rel_base`, and ARM EHABI builds using decoder declarations.
