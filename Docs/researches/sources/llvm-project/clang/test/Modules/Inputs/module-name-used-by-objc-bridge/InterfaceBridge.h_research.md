# Research: sources/llvm-project/clang/test/Modules/Inputs/module-name-used-by-objc-bridge/InterfaceBridge.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/module-name-used-by-objc-bridge/InterfaceBridge.h`
Typedefs `Foo *Bar` with `__attribute__((objc_bridge(Interface)))`; role is ensuring module name use doesn’t conflict with ObjC bridge type resolution.
