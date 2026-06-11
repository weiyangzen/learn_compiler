# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMInstrFormats.td

Source group: `group-006478-364524b5365c`
Grouped report: `Docs/researches/groups/group-006478-364524b5365c_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMInstrFormats.td`
- Purpose: shared TableGen infrastructure for ARM-family instruction descriptions: encoding formats, TSFlags metadata, operand classes, alias helpers, and reusable instruction templates for ARM, Thumb, Thumb2, VFP, NEON, and MVE-related forms.
- Important symbols/configuration: `Format`, `AddrMode`, `IndexMode`, and `Domain` enums; `InstTemplate` and `Encoding`; operand definitions like `pred`, `cc_out`, `s_cc_out`, `vpred_r`, `vpred_n`, shift-immediate operands, `complexrotateop`, `saturateop`; alias helpers (`ARMInstAlias`, `tInstAlias`, `MVEInstAlias`, etc.).
- Key structural role: `InstTemplate` packs `AM`, `IM`, `Form`, domain, and several flags into `TSFlags`; the comment explicitly says this layout must stay synchronized with `ARMBaseInfo.h`, making this file part of ABI-like backend metadata.
- Dependencies visible here: many named parser/decoder/encoder/print methods are string-coupled to C++ implementations; predicate symbols such as `IsARM`, `IsThumb2`, `HasNEON`, `HasVFP2`, `HasMVEInt` are assumed from the broader ARM backend.
- Integration role: nearly every ARM backend `.td` file builds on these classes. It defines the common “language” for opcode encodings, asm syntax, pseudo expansion, pattern predicates, VFP/NEON post-encoders, and MVE VPT operand modeling.
- Risks and study notes: this is easy to break globally. Small edits can affect emitted encodings, disassembly, scheduler metadata, predicate availability, or pseudo lowering across the whole backend. Study top-down: metadata enums and operands first, then generic templates (`I`, `sI`, `Thumb2I`, `VFPI`, `NeonI`), then the specialized load/store and VFP/NEON encoding helpers.
