# Research: sources/llvm-project/clang/test/InterfaceStubs/windows.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/InterfaceStubs/windows.cpp`
Purpose: smoke test for MSVC mangling and merged IFS emission on Windows targets. Important symbol: `int helloWindowsMsvc();` and expected `?helloWindowsMsvc@@YAHXZ`. Integration: covers non-Itanium name handling. Risk/study: avoids linker invocation with `-S`, so this is purely frontend/IFS-driver coverage.
