# Research: sources/llvm-project/llvm/include/llvm/MC/MCWasmObjectWriter.h

Source group: `group-006222-952b5df162f2`
Grouped report: `Docs/researches/groups/group-006222-952b5df162f2_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCWasmObjectWriter.h`
Defines the Wasm object-target writer interface: format tag, `is64Bit`/`isEmscripten` properties, and target hook `getRelocType(...)` based on `MCValue`, fixup, section, and locality. Factory functions build standard or DWO writers; integration is relocation typing for Wasm object emission.
