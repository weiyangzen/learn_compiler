# Research: sources/llvm-project/clang/test/CIR/CodeGen/call.cpp

Source group: `group-005054-bb1583b58bec`
Grouped report: `Docs/researches/groups/group-005054-bb1583b58bec_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/call.cpp`
- Purpose: C++ call-lowering coverage for direct calls, return values, pointer arguments, indirect function pointers, varargs, aggregate returns, `noexcept`, trivial destructor calls on scalar temporaries, and template-instantiated callable parameters.
- Important symbols/config: `f2`, `f4`, `f6`, `f7`, `f9`, `f11`, `f12`, `f14`, `f16`, `TakesFunc`, `use_TakesFunc`.
- Dependencies/integration: verifies mangled names, indirect `cir.call`, aggregate-return temporaries, `nothrow` marking for `noexcept`, and template-generated function-pointer parameter types.
- Risks/study notes: `TakesFunc` is a useful study anchor for how a function template receiving a callable reference becomes a loaded function pointer and indirect call in CIR/LLVM.
