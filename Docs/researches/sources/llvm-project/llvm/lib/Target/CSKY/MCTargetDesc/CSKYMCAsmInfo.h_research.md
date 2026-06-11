# Research: sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYMCAsmInfo.h

Source group: `group-006497-f6db93fdfb38`
Grouped report: `Docs/researches/groups/group-006497-f6db93fdfb38_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYMCAsmInfo.h`
- Purpose: declaration of the CSKY MC asm-info class and the specifier enum namespace.
- Important symbols/configuration: `CSKYMCAsmInfo`, `printSpecifierExpr`, and `CSKY::Specifier` enum values like `S_ADDR`, `S_ADDR_HI16`, `S_GOT`, `S_PLT`, `S_TLSIE`, `S_TLSGD`, `S_TPOFF`.
- Dependencies: ELF asm-info base classes and MC expression/value types.
- Integration role: defines the specifier namespace shared by machine-inst lowering, asm printing, and ELF relocation selection.
- Risks: enum stability matters across multiple layers. Some values encode semantic distinctions not visible in printed syntax.
- Study notes: this header plus `CSKYBaseInfo.h` are the smallest shared contracts to learn first before reading the larger MC/backend files.
