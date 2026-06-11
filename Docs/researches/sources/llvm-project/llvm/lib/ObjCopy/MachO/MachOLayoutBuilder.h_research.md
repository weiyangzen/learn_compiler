# Research: sources/llvm-project/llvm/lib/ObjCopy/MachO/MachOLayoutBuilder.h

Source group: `group-006365-e54099ea5cc3`
Grouped report: `Docs/researches/groups/group-006365-e54099ea5cc3_research.md`

## `sources/llvm-project/llvm/lib/ObjCopy/MachO/MachOLayoutBuilder.h`
- Purpose: declaration of the Mach-O layout recomputation helper and its code-signature metadata.
- Important symbols/config:
  - `CodeSignatureInfo` packages alignment, block size, hash size, header sizing, and final code-signature placement/output metadata.
  - `MachOLayoutBuilder` stores `Object &`, output bitness, output filename, page size, `StringTableBuilder`, and optional `__LINKEDIT` pointer.
  - Public API is minimal: `layout()`, `getStringTableBuilder()`, `getCodeSignature()`.
- Dependencies/integration:
  - Depends on `MachOObject.h` for the mutable object model and `MachOObjcopy.h` for Mach-O objcopy-facing types.
  - Intended to be a pre-write normalization stage for Mach-O emission.
- ABI/binary-tooling details:
  - `getStringTableBuilderKind` switches between object-file and linked-image string-table encoding modes, and 32/64-bit variants.
  - Code-signature constants encode Apple-specific binary layout assumptions.
- Risks:
  - The header explicitly notes that code-signature constants/calculations must stay synchronized with LLD.
  - Layout correctness depends on `PageSize`, which is supplied externally.
- Study notes:
  - This header is small but high-leverage: it defines the state that `MachOWriter` relies on after mutation-heavy objcopy operations.
