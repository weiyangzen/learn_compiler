# Research: sources/llvm-project/llvm/lib/Target/ARC/ARCInstrInfo.td

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/ARCInstrInfo.td`
Defines actual ARC instructions, custom DAG nodes, patterns, pseudo-instructions, and instruction mappings. This is the semantic layer on top of `ARCInstrFormats.td`.

Important contents:
- ARC-specific DAG nodes: `GAWRAPPER`, `CMP`, `CMOV`, `BRcc`, `BL`, `JL`, `RET`, call-sequence nodes.
- Pseudos: `ADJCALLSTACK*`, `GETFI`, far stores, `CTLZ`, `CTTZ`, compare-and-branch pseudos.
- Full arithmetic/logical/load/store/call/branch instruction families, including compact 16-bit forms.
- Load/store multiclasses encode pre/post-increment variants and populate `ArcLdStRel` filter class.
- `getPostIncOpcode : InstrMapping` derives post-increment opcodes from base opcode plus mode bits.

Integration:
- Drives generated instruction info, asm writer, disassembler tables, SD-node enums, and selector patterns.
- `ARCOptAddrMode` uses the generated `getPostIncOpcode`.

Risks / study notes:
- Pattern coverage is uneven: some far store operations stay pseudo-based, and some custom nodes are only partially lowered elsewhere.
- Branch pseudos reserve 8-byte size pessimistically to allow later expansion.
