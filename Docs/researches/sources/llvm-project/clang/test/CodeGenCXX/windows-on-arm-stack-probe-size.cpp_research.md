# Research: sources/llvm-project/clang/test/CodeGenCXX/windows-on-arm-stack-probe-size.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/windows-on-arm-stack-probe-size.cpp`
Purpose: smoke-test that static object destruction registration still routes through `atexit` on ARM Windows MSVC and Windows Itanium. Important symbols are class `C`, static `sc`, and `f(const C&)`. Dependencies are global object lifetime lowering and target runtime hookup. Study note: despite the filename, the visible check is a simple `atexit` presence test.
