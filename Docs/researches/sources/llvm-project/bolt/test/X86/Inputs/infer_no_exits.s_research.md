# Research: sources/llvm-project/bolt/test/X86/Inputs/infer_no_exits.s

## Purpose
This assembly fixture tests BOLT's inference of exceptional exits and no-exit behavior from C++ exception tables. It intentionally includes call-site ranges and landing pads that can be misread if a tool relies only on direct branch structure.

## Important APIs/Data Structures
The file defines `_Z3fooi` and `main`. Exception APIs include `__cxa_allocate_exception`, `__cxa_free_exception`, `__cxa_throw`, `__cxa_begin_catch`, `_Unwind_Resume`, and `_ZSt9terminatev`. Data structures include two `.gcc_except_table` regions, call-site tables, a type table with catch-all typeinfo, `DW.ref.__gxx_personality_v0`, and the string `.L.str`.

## Control Flow
`_Z3fooi` throws `std::out_of_range` when its integer argument is zero, including a cleanup landing pad if construction of the exception object fails. Otherwise it returns zero. `main` calls `_Z3fooi(0)` from a protected range, routes exceptions to a catch block, begins the catch, then terminates. A deliberately odd `.Lgarbage` label and edited call-site span make the EH metadata the critical source of truth.

## Dependencies
The fixture depends on the C++ runtime, the unwinder personality, standard exception typeinfo for `std::out_of_range`, and x86-64 ELF exception table encodings. It also uses PLT calls, GOTPCREL loads, and CFI directives.

## Integration Points
BOLT must reconcile instruction-level CFG recovery with LSDA call-site ranges. The file integrates with tests that checks whether BOLT can infer that some paths never return because they call `__cxa_throw`, `_Unwind_Resume`, or `std::terminate`.

## Risks
The unusual range ending at `.Lgarbage` can expose off-by-one or stale-label bugs in call-site parsing. Misclassifying the catch path as a normal returning path would distort function layout and profile inference. Removing apparent unreachable code could break EH table offsets.

## Test/Build Signals
Signals include successful assembly, correct discovery of two functions with personalities, preserved LSDA records, and BOLT output that treats throw, resume, and terminate calls as non-returning where appropriate.
