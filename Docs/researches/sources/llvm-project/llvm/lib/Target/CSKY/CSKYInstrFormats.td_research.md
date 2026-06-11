# Research: sources/llvm-project/llvm/lib/Target/CSKY/CSKYInstrFormats.td

Source group: `group-006496-27d85c86b6a4`
Grouped report: `Docs/researches/groups/group-006496-27d85c86b6a4_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYInstrFormats.td`
- Purpose: foundational TableGen encoding definitions for most 32-bit CSKY instructions, plus the address-mode taxonomy recorded into `TSFlags`.
- Important symbols/configuration: `AddrMode*` values feed `CSKYInst` via `TSFlags{4-0}`, `CSKYPseudo` marks codegen-only pseudos, and the rest of the file builds reusable encoding classes such as `J`, `I_12`, `I_LD`, `I_ST`, `R_YXZ`, `R_XZ`, `R_YX`, and many specialized format families.
- Integration, risks, study notes: downstream C++ relies on these exact address-mode bits for stack-offset limit estimation and other mode checks, so format changes ripple into non-TableGen logic; this file is the primary reference for how printed operands, operand order, instruction size, and encoding fields line up.
