# Research: sources/llvm-project/clang/test/CodeGenCXX/static-init-3.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/static-init-3.cpp`
Tests a template static reference member initialized via `X1<T>::get()` where `get()` itself touches a local static and a static reference. The important symbols are `X0`, `X1`, `instance`, and the two `X2` specializations; the checks look for linkonce globals for those references. This guards pre-execution-time instantiation and initialization ordering for recursive-looking template statics.
