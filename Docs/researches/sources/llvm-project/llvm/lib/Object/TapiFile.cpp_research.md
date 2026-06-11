# Research: sources/llvm-project/llvm/lib/Object/TapiFile.cpp

Source group: `group-006369-c404fb053aeb`
Grouped report: `Docs/researches/groups/group-006369-c404fb053aeb_research.md`

## `sources/llvm-project/llvm/lib/Object/TapiFile.cpp`
- Purpose: adapter turning a TextAPI `InterfaceFile` plus architecture selection into a `SymbolicFile` of exported/imported symbols.
- Important symbols: helper `getFlags`/`getType`; `TapiFile` constructor populating `Symbols`; `moveSymbolNext`, `printSymbolName`, `getSymbolType`, `getSymbolFlags`, `symbol_begin/end`.
- Dependencies/integration: depends on `llvm/TextAPI/*` and Mach-O naming conventions, especially Objective-C class/metaclass/ivar prefixes.
- Risks: this is symbol-only metadata, not a real object layout; Objective-C symbol synthesis has a macOS+i386 special case using ObjC1 naming, which is important when comparing against modern ObjC2 outputs.
