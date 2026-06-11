# Research: sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/RuntimeDyldCOFF.cpp

Source group: `group-006338-be06e308a925`
Grouped report: `Docs/researches/groups/group-006338-be06e308a925_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/RuntimeDyldCOFF.cpp`
Purpose: implements COFF-specific RuntimeDyld entrypoints plus DLL-import stub allocation.

Important symbols/configuration:
- `LoadedCOFFObjectInfo` currently returns an empty `OwningBinary<ObjectFile>` from `getObjectForDebug`; unlike ELF, there is no debug-object reconstruction here.
- `RuntimeDyldCOFF::create` dispatches to target-specialized subclasses for `x86`, `thumb`, `x86_64`, `aarch64`.
- `getSymbolOffset` uses `cantFail(Sym.getValue())`, reflecting COFF relocatable semantics where symbol “value” is already an offset.
- `getDLLImportOffset` allocates aligned pointer-sized import entries in the section stub area and adds a relocation against the real imported symbol.
- `relocationNeedsDLLImportStub` recognizes targets named with `__imp_`.

Dependencies/integration:
- Sits on top of the common `loadObjectImpl` flow from `RuntimeDyldImpl`.
- Uses `RuntimeDyldCOFF.h` helpers like `PointerSize`, `PointerReloc`, and import prefix policy.
- Target-specific subclasses in `Targets/` own actual relocation semantics.

Risks:
- Debug object support is effectively absent in this file.
- DLL import handling relies on naming convention `__imp_`; malformed/mismatched names skip this path.
- `cantFail` in `getSymbolOffset` assumes COFF symbol values are always obtainable.

Study notes:
- This file is intentionally thin; most interesting COFF behavior is delegated to target backends and the common loader.
