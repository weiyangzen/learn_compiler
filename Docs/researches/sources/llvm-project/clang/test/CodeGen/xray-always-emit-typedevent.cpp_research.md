# Research: sources/llvm-project/clang/test/CodeGen/xray-always-emit-typedevent.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/xray-always-emit-typedevent.cpp`
Typed-event analogue of the prior test, forcing emission of `llvm.xray.typedevent` inside a never-instrumented function. The core dependency is XRay typed-event lowering.
