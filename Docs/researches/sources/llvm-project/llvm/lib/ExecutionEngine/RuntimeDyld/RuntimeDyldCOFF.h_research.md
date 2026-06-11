# Research: sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/RuntimeDyldCOFF.h

Source group: `group-006338-be06e308a925`
Grouped report: `Docs/researches/groups/group-006338-be06e308a925_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/RuntimeDyldCOFF.h`
Purpose: declares the common COFF backend base class shared by target-specific COFF loaders.

Important symbols/configuration:
- `RuntimeDyldCOFF` inherits `RuntimeDyldImpl`.
- Constructor captures `PointerSize` and `PointerReloc`; these parameterize DLL import/GOT-like entry creation.
- `getImportSymbolPrefix()` hardcodes `__imp_`.
- `sizeAfterAddingDLLImportStub` aligns the current size to pointer size and appends one pointer-sized entry.

Dependencies/integration:
- Target-specific subclasses created in `RuntimeDyldCOFF::create` use this base for shared import-stub logic.
- Works with `StubMap`, `RelocationRef`, and common symbol/section machinery from `RuntimeDyldImpl`.

Risks:
- Only 4-byte and 8-byte pointer sizes are accepted.
- The import-symbol prefix policy is centralized here; cross-toolchain COFF quirks would need adjustment in this layer.

Study notes:
- Read this header before COFF target backends; it explains the shared import-entry model and ctor invariants.
