# Research: sources/llvm-project/llvm/include/llvm/MC/MCDecoderOps.h

Source group: `group-006220-9133c107aaad`
Grouped report: `Docs/researches/groups/group-006220-9133c107aaad_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCDecoderOps.h`
Purpose: opcode enumeration for the disassembler table/state-machine interpreter. Important symbols: `DecoderOps` values like `OPC_Scope`, `OPC_SwitchField`, `OPC_CheckPredicate`, `OPC_Decode`, `OPC_SoftFail`. Dependencies: none beyond namespace. Integration role: shared contract between table generators and table interpreters for compressed decode programs. Risks/study notes: semantics are encoded only in comments here; any producer/consumer mismatch would corrupt decode behavior silently.
