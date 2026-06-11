# Research: sources/llvm-project/clang/test/CIR/CodeGen/try-catch-non-trivial-copy.cpp

Source group: `group-005063-61bc7b1df8ea`
Grouped report: `Docs/researches/groups/group-005063-61bc7b1df8ea_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/try-catch-non-trivial-copy.cpp`
Purpose: end-to-end EH codegen test for catches that bind by value to non-trivially copied exception objects, including one copy ctor with defaulted extra args.

Important symbols/configuration: `MyException`, `WithDefault`, `test_non_trivial_exception_copy`, `test_copy_ctor_extra_args`; runs CIR emission, CFG flattening, EHABI lowering, CIR->LLVM, and classic LLVM CodeGen comparison. The key CIR op is `cir.construct_catch_param non_trivial_copy`, initially referencing synthesized helper thunks like `@__clang_cir_catch_copy__ZTS11MyException` tagged `cir.eh.catch_copy_thunk`.

Dependencies/integration: exercises `mayThrow`, typeinfo globals (`_ZTI...`), `__cxa_get_exception_ptr`, `__cxa_begin_catch`, `__cxa_end_catch`, and `__clang_call_terminate`. It validates that pre-lowering CIR models catch binding explicitly, flattening preserves the catch-copy reference, and EHABI lowering inlines/removes the thunk and converges toward classic LLVM EH shape.

Risks/study notes: this file is mainly about correctness of catch-object lifetime and cleanup ordering. Watch the duplicated `__cxa_end_catch` on unwind paths, the terminate landing pad for copy-ctor failure, and the preservation of default arguments (`42`) when thunk bodies are cloned into lowered catch handlers.
