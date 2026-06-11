# Research: sources/llvm-project/clang/test/CIR/CodeGen/try-catch.cpp

Source group: `group-005063-61bc7b1df8ea`
Grouped report: `Docs/researches/groups/group-005063-61bc7b1df8ea_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/try-catch.cpp`
Purpose: broad coverage test for CIR C++ `try`/`catch` codegen across empty tries, `catch (...)`, typed catches, references, arrays, complex types, aggregates, member pointers, cleanup in try bodies, and catch-parameter initialization.

Important symbols/configuration: many small functions such as `call_function_inside_try_catch_all`, `call_function_inside_try_catch_with_exception_type`, `cleanup_inside_try_body`, `init_catch_param_with_type_int`, and record types `S`, `CustomError`, `Record`. The file checks CIR structural ops like `cir.try`, `cir.begin_catch`, `cir.init_catch_param {scalar|reference|pointer|trivial_copy}`, cleanup scopes, and explicit `cir.resume`.

Dependencies/integration: compares CIR against both CIR->LLVM and classic CodeGen (`OGCG`) using the Itanium EH runtime model: `__gxx_personality_v0`, `landingpad`, `llvm.eh.typeid.for`, `__cxa_begin_catch`, `__cxa_end_catch`. It also documents where CIR keeps more source-structured regions while LLVM CFG is already flattened into dispatch, resume, and cleanup blocks.

Risks/study notes: this is a key semantic map for catch parameter categories. Note the distinction between trivial aggregate copies, by-reference binding, pointer/array decay behavior, and cleanup ordering when local destructors execute before entering catch handlers. Several tests also expose current shape differences: CIR keeps higher-level intent; OGCG often materializes explicit temp slots and ABI-specific address adjustments.
