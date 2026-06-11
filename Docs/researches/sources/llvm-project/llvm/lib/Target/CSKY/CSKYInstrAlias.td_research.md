# Research: sources/llvm-project/llvm/lib/Target/CSKY/CSKYInstrAlias.td

Source group: `group-006496-27d85c86b6a4`
Grouped report: `Docs/researches/groups/group-006496-27d85c86b6a4_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYInstrAlias.td`
- Purpose: defines textual assembler aliases for common mnemonics and pseudo/relocation-backed spellings, especially around branches and constant-pool loads.
- Important symbols/configuration: aliases cover `nop`, `bsr`, `grs`, `jbsr`, 16-bit `jbr/jbt/jbf`, `lrw`, `jsri`, and `jmpi`; multiple aliases select between pseudo symbol forms (`PseudoLRW*`, `PseudoJSRI32`, `PseudoJMPI32`) and constpool-symbol forms (`LRW*`, `JSRI32`, `JMPI32`).
- Integration, risks, study notes: these aliases are the assembly-facing layer over instruction/operand classes defined elsewhere, so operand-type distinctions like `bare_symbol` vs `constpool_symbol` matter; ambiguity is controlled by predicates such as `iHasE2` and by operand-class matching.
