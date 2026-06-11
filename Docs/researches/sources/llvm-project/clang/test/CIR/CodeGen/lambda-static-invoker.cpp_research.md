# Research: sources/llvm-project/clang/test/CIR/CodeGen/lambda-static-invoker.cpp

Source group: `group-005059-cbbde0b53228`
Grouped report: `Docs/researches/groups/group-005059-cbbde0b53228_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/lambda-static-invoker.cpp`
- Purpose: tests captureless lambda conversion to function pointers, including reference parameters and generic lambdas returning `void`.
- Important symbols/configuration: `g3` and `use_void_lambda`; key generated functions are lambda `operator()`, static `__invoke`, and conversion operators such as `cvPFiRKiEEv` / `cvPFDaT_EIiEEv`.
- Dependencies/integration: checks end-to-end flow from closure object to function pointer to invoker call; CIR uses `cir.get_global` for the invoker and stores function pointers in typed CIR function-pointer slots.
- Risks/study notes: emission order differs in OGCG, so the substantive invariant is symbol shape and call wiring, not source order; generic lambda conversion also stresses template-instantiated operator names.
