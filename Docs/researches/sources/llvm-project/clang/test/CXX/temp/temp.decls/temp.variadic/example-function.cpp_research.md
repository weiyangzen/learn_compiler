# Research: sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/example-function.cpp

Source group: `group-005099-ac3769052d48`
Grouped report: `Docs/researches/groups/group-005099-ac3769052d48_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/example-function.cpp`
Purpose: minimal `std::function`-style variadic wrapper from N2080, validating function-type partial specialization and parameter-pack forwarding. Important symbols are `invoker_base<R, Args...>`, `functor_invoker<F, R, Args...>`, and `function<R(Args...)>` with raw-pointer cloning / swapping; dependencies are only local templates and ordinary callable conversions, and the main risk is semantic incompleteness rather than parser issues: null `invoker` on default construction, no move support, and unchecked `operator()`.
