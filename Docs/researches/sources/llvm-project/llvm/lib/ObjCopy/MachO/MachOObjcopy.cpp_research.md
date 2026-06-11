# Research: sources/llvm-project/llvm/lib/ObjCopy/MachO/MachOObjcopy.cpp

Source group: `group-006365-e54099ea5cc3`
Grouped report: `Docs/researches/groups/group-006365-e54099ea5cc3_research.md`

## `sources/llvm-project/llvm/lib/ObjCopy/MachO/MachOObjcopy.cpp`
- Purpose: top-level Mach-O objcopy driver. It applies section/symbol/load-command mutations, handles universal binaries and archives, and delegates final emission to `MachOWriter`.
- Important symbols/config:
  - `removeSections`, `markSymbols`, `updateAndRemoveSymbols`.
  - Load-command editing: `processLoadCommands`, `updateLoadCommandPayloadString`, `buildRPathLoadCommand`.
  - Section mutation helpers: `dumpSectionToFile`, `addSection`, `findSection`, `updateSection`, `isValidMachOCannonicalName`.
  - Entry points: `executeObjcopyOnBinary`, `executeObjcopyOnMachOUniversalBinary`.
- Dependencies/integration:
  - Uses `MachOReader`/`MachOWriter`, `MachOObject`, `Archive` helpers, and `MultiFormatConfig` for fat binaries.
  - Consumes generic `CommonConfig` plus Mach-O-specific `MachOConfig`.
- ABI/binary-tooling details:
  - Canonical section names are `"segment,section"` and are validated to Mach-O’s 16-byte field limits.
  - `processLoadCommands` mutates `LC_RPATH`, `LC_ID_DYLIB`, `LC_LOAD_DYLIB`, `LC_LOAD_WEAK_DYLIB`, and may delete empty segment commands.
  - Universal-binary path rewrites each slice independently, then rebuilds the fat container.
- Risks:
  - `StripAll` also clears relocations from sections, which is a strong semantic change.
  - Section updates cannot grow past the previous size.
  - Duplicate/new-invalid RPATHs are rejected, and some load command families are still unsupported.
  - `MH_PRELOAD` is explicitly unsupported.
- Study notes:
  - The mutation order is: dump sections, remove sections, mark/remove symbols, mutate sections, then mutate load commands.
  - Universal-binary handling is mostly orchestration; single-slice behavior lives in the regular Mach-O path.
