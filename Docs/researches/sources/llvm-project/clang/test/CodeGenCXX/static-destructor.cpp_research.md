# Research: sources/llvm-project/clang/test/CodeGenCXX/static-destructor.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/static-destructor.cpp`
Verifies how global destructors are registered with `__cxa_atexit` across ABIs whose destructor signatures differ. On x86 and ARM, `Foo::~Foo` can be registered directly; on wasm a wrapper function must be emitted and registered instead. This is ABI-sensitive binary-tooling coverage for destructor pointer typing and calling convention tolerance.
