# Research: sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMUnwindOpAsm.cpp

Source group: `group-006489-2afecae6cba2`
Grouped report: `Docs/researches/groups/group-006489-2afecae6cba2_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMUnwindOpAsm.cpp`
- Purpose: assembles ARM EHABI unwind directives into compact opcode byte streams.
- Core pieces: internal `UnwindOpcodeStreamer` writes bytes in EHABI-required MSB-to-LSB-within-word order; `UnwindOpcodeAssembler` methods emit register-save, VFP-save, SP-set, SP-adjust, and final packed records.
- Important behaviors: `EmitRegSave` chooses among compact one-byte, two-byte, and special RA-auth encodings; `EmitVFPRegSave` compresses runs of saved D registers; `EmitSPOffset` emits compact increments/decrements or ULEB128 form for large positive adjustments.
- Finalization: `Finalize` selects personality format (`pr0` vs `pr1`/`pr2` vs explicit personality), writes size/prefix bytes, reverses op groups using `OpBegins`, and pads trailing bytes with `FINISH`.
- Dependencies: `ARMEHABI` opcode constants and `encodeULEB128`.
- Integration role: utility beneath ARM exception-table emission, converting higher-level unwind directives into `.ARM.exidx`/EHABI compact model payload bytes.
- Risks: layout is format-sensitive: byte order within 32-bit words, opcode reversal, and size-word rounding all matter. Assertions enforce EHABI limits such as at most 256 extra words.
- Study notes: the unusual byte ordering is the key detail. Read `Finalize` together with `UnwindOpcodeStreamer::EmitByte` to understand why opcodes are stored in reverse-looking order.
