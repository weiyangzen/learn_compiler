# Research: sources/llvm-project/llvm/lib/Target/BPF/Disassembler/BPFDisassembler.cpp

Source group: `group-006495-89171e2e578e`
Grouped report: `Docs/researches/groups/group-006495-89171e2e578e_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/Disassembler/BPFDisassembler.cpp`
Purpose: MC-layer disassembler for 64-bit BPF instructions. Key symbols: `BPFDisassembler`, register decoder tables for `R*`/`W*`, `readInstruction64`, and the generated `DecoderTableBPF64`/`DecoderTableBPFALU3264`; it depends on `BPFMCTargetDesc`, `MCDecoder`, and subtarget feature bits. Integration role: selects the right decode table, handles endianness, and expands `LD_imm64`/`LD_pseudo` to 16-byte instructions. Risks/study: BPF byte layout and big-endian nibble handling are subtle, and feature-gated ALU32 decoding changes the selected matcher.
