# Research: sources/llvm-project/llvm/include/llvm/MC/MCSymbolWasm.h

Source group: `group-006222-952b5df162f2`
Grouped report: `Docs/researches/groups/group-006222-952b5df162f2_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCSymbolWasm.h`
Wasm symbol carries optional Wasm symbol type, visibility/weak/comdat/linking-section suppression flags, import/export naming, GOT/init-array usage, function signature, global/table typing, and optional symbol size. Visible defaults matter: absent type implies data, absent import module defaults to `"env"`, and absent import name defaults to the symbol name; these silent defaults are the main study risk.
