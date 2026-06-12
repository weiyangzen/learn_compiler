# Research: sources/llvm-project/bolt/test/X86/Inputs/exc4sw.S

## Purpose
This file is a C++ exception-handling and shrink-wrapping fixture for BOLT. It was generated from `g++ exception4.cpp -fomit-frame-pointer -S -O3` and manually adjusted to trigger shrink wrapping in `main`. The goal is to stress BOLT's interaction with CFI, LSDA tables, landing pads, cold outlining, and exception type metadata.

## Important APIs/Data Structures
The executable functions are `_Z3fooi`, `_Z11filter_onlyi`, `_Z12never_throwsv`, and `main`. Runtime dependencies include `__cxa_allocate_exception`, `__cxa_throw`, `__cxa_begin_catch`, `__cxa_end_catch`, `__cxa_free_exception`, `__cxa_call_unexpected`, `_Unwind_Resume`, `_Znwm`, `puts`, and `__gxx_personality_v0`. Exception data lives in `.gcc_except_table` LSDA records `.LLSDA13`, `.LLSDA14`, and `.LLSDA15`, with type-info COMDAT objects for `ExcA` through `ExcG` and type-name strings such as `4ExcC` and `4ExcG`.

## Control Flow
`_Z3fooi` always throws either `ExcG` or `ExcC` based on its integer argument. `_Z11filter_onlyi` calls `_Z3fooi` under an exception specification/filter path and resumes or calls unexpected handling. `_Z12never_throwsv` prints a cold string but still has an LSDA and unexpected path. `main` sets up callee-saved registers, loops, throws `ExcA`, catches multiple exception cases, allocates and throws an `int *`, calls `filter_only`, handles `ExcC` and `ExcG`, and exits through `.Lmyexit`; numerous `.LEHB`/`.LEHE` ranges map throwing regions to landing pads.

## Dependencies
This file depends on the Itanium C++ ABI exception runtime, GCC exception table encodings, x86-64 ELF COMDAT typeinfo sections, and correct CFI state transitions. It requires C++ runtime libraries to link and execute, although BOLT tests may use it mainly as an object-level or binary-rewrite input.

## Integration Points
BOLT uses this fixture to validate shrink wrapping and exception metadata preservation. Integration points include `.cfi_personality`, `.cfi_lsda`, `.gcc_except_table` call-site tables, action tables, type tables, landing pad labels, cold code candidates, and CFI restore/remember-state regions.

## Risks
Exception tables are extremely sensitive to code movement. If BOLT or a manual edit changes landing pad placement, call-site range boundaries, or CFI offsets without matching LSDA updates, unwinding and catch dispatch can break. The manual shrink-wrap modification means regenerating from source would likely lose the intended layout.

## Test/Build Signals
Useful signals include successful assembly and link against the C++ ABI runtime, `llvm-readelf --unwind` or `llvm-dwarfdump --eh-frame` showing coherent CFI, and `llvm-objdump` showing `.gcc_except_table` relocations to the expected landing pads and typeinfo objects. A BOLT regression test should verify that rewritten LSDA call-site entries still target the correct handlers.
