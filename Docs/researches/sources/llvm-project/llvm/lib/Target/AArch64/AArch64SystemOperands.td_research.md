# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SystemOperands.td

Source group: `group-006420-0d068497feda`
Grouped report: `Docs/researches/groups/group-006420-0d068497feda_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SystemOperands.td`
Purpose: TableGen source defining symbolic AArch64 system operands, barrier options, cache/TLB maintenance aliases, PState/SVCR operands, system registers, and related searchable lookup tables.

Important symbols/configuration:
- Uses `SearchableTable.td` plus `GenericEnum`, `GenericTable`, and `SearchIndex` to generate lookup tables by name/encoding.
- Defines feature predicates like `HasCCPP`, `HasPAN`, `HasPsUAO`, `HasCONTEXTIDREL2`.
- Major operand classes include `AT`, `DB`, `DBnXS`, `DC`, `IC`, `ISB`, `TSB`, `PRFM`, `SVEPRFM`, `RPRFM`, `SVEPREDPAT`, `PStateImm0_15`, `PStateImm0_1`, `SVCR`, `PSB`, `BTI`, `TLBI`, `TLBIP`, `PLBI`, `SysReg`, `GIC`, `GSB`, `GICR`.
- `SysReg` / `RWSysReg` / `ROSysReg` / `WOSysReg` enumerate large sets of architected registers with encodings and feature guards.
- Multiclasses such as `TLBITableBase` and `PLBI` compress repetitive alias families into generated tables.

Dependencies/integration:
- Declaratively depends on AArch64 feature names (`AArch64::Feature...`) exposed elsewhere.
- Feeds generated lookup/validation data used by assembly parsing, alias resolution, instruction encoding/decoding, and system-operand semantic checks.

Risks:
- The file is encoding-heavy and repetitive; collisions or wrong feature guards are easy to introduce and hard to spot manually.
- Some tables build stringified `RequiresStr` or lists of requirements; those conventions must stay consistent with consumers.
- Alias families (`TLBI`, `PLBI`, system-register variants across ELs/features) multiply maintenance cost when the ISA evolves.

Study notes:
- Treat this as schema/data, not algorithmic code.
- The recurring pattern is: define a compact class, generate a searchable table, then instantiate many entries with feature gating.
- The visible subset includes extensive newer ISA coverage: MTE, SME, GICv5, S1POE2, v9.x system registers.
