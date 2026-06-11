# Research: sources/llvm-project/llvm/lib/Object/RelocationResolver.cpp

Source group: `group-006369-c404fb053aeb`
Grouped report: `Docs/researches/groups/group-006369-c404fb053aeb_research.md`

## `sources/llvm-project/llvm/lib/Object/RelocationResolver.cpp`
- Purpose: table of architecture/object-format-specific relocation support predicates and resolver functions, plus dispatch via `getRelocationResolver` and execution via `resolveRelocation`.
- Important symbols: `supports*`/`resolve*` pairs for ELF, COFF, Mach-O, and Wasm targets; `isAMDGPU`; `getELFAddend`; `getRelocationResolver`; `resolveRelocation`.
- Dependencies/integration: depends on `ObjectFile`, `RelocationRef`, per-format constants (`ELF.h`, `COFF.h`, `MachO.h`, `Wasm.h`), and `Triple`.
- Risks: support is intentionally partial and many unsupported targets return `{nullptr, nullptr}`; some paths hard-fail on addend extraction errors; several formulas have caveats (`FIXME` for MIPS32 implicit addends, Wasm mostly returning `LocData`); RELA handling special-cases LoongArch and RISC-V to preserve both `LocData` and `Addend`.
