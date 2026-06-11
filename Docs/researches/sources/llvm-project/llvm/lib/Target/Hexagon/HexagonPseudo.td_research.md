# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonPseudo.td

Source group: `group-006514-b3246b3f08e9`
Grouped report: `Docs/researches/groups/group-006514-b3246b3f08e9_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonPseudo.td`

- Purpose: defines Hexagon pseudo-instructions, parser-only forms, helper operand leaves, and various non-encoding abstractions used by instruction selection, prologue/epilogue lowering, HVX lowering, post-RA expansion, and assembler parsing.
- Important symbols/config: foundational leaves `I1/I32/I64/F32/F64`; call/return pseudos (`ADJCALLSTACK*`, `PS_call_*`, `PS_tailcall_*`, `PS_jmpret*`, `EH_RETURN_JMPR`); frame-index pseudos (`PS_fi`, `PS_fia`); loop extended forms; control-register access pseudos (`PS_readcr`, `PS_readcr64`); HVX pseudos (`PS_vsplatr*`, `PS_vsplati*`, `PS_vloadr*`, `PS_vstorer*`, `PS_vselect`, `PS_qtrue`, `PS_qfalse`, `PS_vdd0`); circular buffer pseudos; and `PS_crash`.
- Dependencies: references many instruction classes and itineraries defined elsewhere (`InstHexagon`, `Pseudo`, `LDInst`, `STInst`, `T_Call`, `T_JMP`, HVX roots). A large fraction are marked `isCodeGenOnly`, `isAsmParserOnly`, `isPseudo`, or `hasPostISelHook`, so later backend code must expand or interpret them.
- Integration role: this file is the glue layer between declarative patterns and real encodings. Core pattern files select many of these pseudos first, then later passes expand them once frame indices, calling conventions, HVX details, or target-specific control flow are known.
- Risks: many defs intentionally emit empty strings or `.error "should not emit"`, so backend expansion coverage is critical. `Defs`/`Uses`, extendability flags, and memory metadata are part of correctness here; mistakes affect register allocation, scheduling, frame elimination, or hazard handling even before expansion. The instrprof pseudo is especially sensitive because its comment promises nonstandard register preservation assumptions.
- Study notes: useful clusters are: generic scalar pseudos near the top, call/return/tail-call support in the middle, and HVX helper pseudos later in the file. When reading pattern files, treat this file as the catalog of intermediate machine ops they are allowed to select.
