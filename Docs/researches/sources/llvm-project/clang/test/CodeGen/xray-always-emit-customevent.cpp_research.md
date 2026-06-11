# Research: sources/llvm-project/clang/test/CodeGen/xray-always-emit-customevent.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/xray-always-emit-customevent.cpp`
XRay bundle test showing `-fxray-always-emit-customevents` preserves `llvm.xray.customevent` even inside `[[clang::xray_never_instrument]]` functions. Integration role is option-controlled builtin retention independent of normal function instrumentation policy.
