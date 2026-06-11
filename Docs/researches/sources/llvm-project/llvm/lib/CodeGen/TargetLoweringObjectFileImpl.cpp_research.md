# Research: sources/llvm-project/llvm/lib/CodeGen/TargetLoweringObjectFileImpl.cpp

Source group: `group-006315-9ce411b9558b`
Grouped report: `Docs/researches/groups/group-006315-9ce411b9558b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/TargetLoweringObjectFileImpl.cpp`
- Purpose: implements object-file-format-specific lowering for LLVM codegen, mainly section selection, metadata emission, EH encoding, ctor/dtor section selection, and symbol/reference lowering across ELF, Mach-O, COFF, Wasm, XCOFF, and GOFF.
- Important symbols/configuration:
  - `JumpTableInFunctionSection`: hidden CLI override for COFF/x86_64 jump table placement.
  - `GetObjCImageInfo`: extracts Objective-C and Swift-related module flags into emitted image info records.
  - `TargetLoweringObjectFileELF::Initialize`: arch-specific DWARF EH encoding setup (`PersonalityEncoding`, `LSDAEncoding`, `TTypeEncoding`, `CallSiteEncoding`).
  - ELF helpers: `getELFKindForNamedSection`, `getELFSectionType`, `getELFSectionFlags`, `getELFComdat`, `calcUniqueIDUpdateFlagsAndSize`, `selectExplicitSectionGlobal`, `selectELFSectionForGlobal`.
  - Mach-O/COFF/Wasm/XCOFF/GOFF each override `Initialize`, `SelectSectionForGlobal`, explicit section handling, jump table/LSDA/ctor/dtor policies, and some symbol lowering hooks.
- Dependencies:
  - Heavy interaction with `MCContext`, `MCSection*` subclasses, `MCStreamer`, `MCSymbol*`, `TargetMachine`, `MachineModuleInfo*`, `SectionKind`, IR `Module` metadata, and binary-format enums (`ELF`, `COFF`, `MachO`, `Wasm`, `XCOFF`, `GOFF`).
  - Uses frontend/IR metadata contracts such as `llvm.linker.options`, `llvm.dependent-libraries`, `llvm.stats`, `llvm.used`, `MD_associated`, and `MD_elf_section_properties`.
- Integration role:
  - This is the main bridge from IR/global-object properties to concrete assembler/object-file sections and auxiliary records.
  - It also feeds later asm emission by creating/staging stubs, COMDAT associations, linker directives, ObjC image info, CG profile metadata, pseudo-probe metadata, and EH personality/type references.
- Risks:
  - Many target/format conditionals encode ABI rules; small changes can silently break linkers, GC-sections, COMDAT semantics, unwind tables, or metadata consumers.
  - ELF unique-section logic depends on assembler/binutils capabilities; fallback paths may disable `SHF_MERGE` or diagnose incompatible explicit section assignments.
  - Several paths `report_fatal_error` on unsupported COMDAT kinds, invalid section specifiers, unsupported XCOFF features, or wasm limitations.
  - Mach-O and COFF contain special linker-behavior workarounds; regressions are likely if refactored without target-specific tests.
- Study notes:
  - Read per format, not top-to-bottom. ELF is the densest and establishes common patterns: infer `SectionKind` -> flags/type -> group/comdat/unique-id -> `MCSection`.
  - Pay attention to retention and GC interactions: `Used`, `SHF_LINK_ORDER`, `SHF_GNU_RETAIN`, COFF associative COMDATs, wasm retain flag.
  - EH lowering is spread across initialization plus per-format personality/type-reference hooks.
