# Research: sources/llvm-project/clang/test/OpenMP/sections_firstprivate_codegen.cpp

Source group: `group-005911-18b8de954fac`
Grouped report: `Docs/researches/groups/group-005911-18b8de954fac_research.md`

## `sources/llvm-project/clang/test/OpenMP/sections_firstprivate_codegen.cpp`
Purpose: detailed IR regression for `sections firstprivate(...)` with scalars, arrays, class objects, global/static data, template instantiations, lambdas, and Apple blocks.

Important symbols/configuration:
- `St` supplies a default ctor and trivial dtor; `S<T>` has default/value/copy-with-default-arg constructors and conversion operator.
- Global `volatile int g` makes constructors observable in IR.
- `tmain<T>()` tests firstprivate copies of `t_var`, `vec`, `s_arr`, and `var` inside `parallel` + `sections`.
- `main()` has three modes:
  - default: plain `sections firstprivate(..., sivar) nowait`
  - `LAMBDA`: sections inside a capturing lambda
  - `BLOCKS`: sections inside an Objective-C block

Dependencies/integration role:
- Exercises Clang C++ copy semantics during OpenMP privatization and libomp sections lowering.
- Checks generated ctor/dtor traffic, array element copy loops, `llvm.memcpy` for trivial cases, and barriers for non-`nowait` paths.
- Block/lambda modes verify capture materialization before OpenMP outlining.

Risks:
- Extremely ABI-sensitive: constructor selection, temporary lifetime, array-copy loops, and block layout are all asserted.
- Apple-target specifics (`__TEXT,__StaticInit`, block literals) make the test platform-coupled.
- The file mixes many scenarios, so unrelated codegen changes can fail distant checks.

Study notes:
- Useful for seeing when firstprivate uses `memcpy` versus invoking copy constructors.
- Shows that class array firstprivate lowering may synthesize per-element ctor/dtor loops.
- Lambda/block variants demonstrate that OpenMP capture copying composes with language-level capture rewriting.
