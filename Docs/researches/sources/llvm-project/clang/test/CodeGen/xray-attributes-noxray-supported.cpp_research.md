# Research: sources/llvm-project/clang/test/CodeGen/xray-attributes-noxray-supported.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/xray-attributes-noxray-supported.cpp`
Checks that `[[clang::xray_never_instrument]]` still materializes the LLVM attribute even when XRay instrumentation is otherwise off, while `xray_always_instrument` does not. This is about attribute preservation across unsupported/default-off configurations.
