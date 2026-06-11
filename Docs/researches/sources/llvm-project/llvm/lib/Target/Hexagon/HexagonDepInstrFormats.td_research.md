# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonDepInstrFormats.td

Source group: `group-006504-edbafb01a719`
Grouped report: `Docs/researches/groups/group-006504-edbafb01a719_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonDepInstrFormats.td`
- Purpose: generated TableGen library of Hexagon instruction encoding format classes. Each `Enc_<hex>` class inherits `OpcodeHexagon` and defines operand bitfields plus how they pack into the final `Inst` bitvector.
- Important symbols/configuration: the dominant pattern is `bits <N> Field; let Inst{hi-lo} = Field{...};`. Common operand families include scalar registers (`Rs32`, `Rt32`, `Rd32`, `Rdd32`, `Rss32`, `Rtt32`, `Rx32`, `Ru32`, `Ry32`), vector registers (`Vu32`, `Vv32`, `Vd32`, `Vdd32`, `Vxx32`, etc.), predicates (`Pd4`, `Pt4`, `Pu4`, `Pv4`, `Qs4`, `Qv4`, `Qd4`, `Qx4`), immediates (`Ii`, `II`), and control bits/markers (`Mu2`, `Nt8`, `Ns8`, `Os8`, `n1`, `sgp10`).
- Encoding behavior: many classes split a single logical immediate across discontinuous instruction bits, e.g. `let Inst{21-20} = Ii{10-9}; let Inst{7-1} = Ii{8-2};`. Others encode multi-register or predicate combinations, and some formats are minimal or fixed-pattern-only, such as `Enc_e3b0c4` with no declared operand fields.
- Dependencies: depends on `OpcodeHexagon` and on a broader TableGen environment that defines the underlying `Inst` bitvector and operand naming conventions. This file does not define instructions itself; it provides reusable encoding templates.
- Integration role: instruction definitions elsewhere can mix in one of these `Enc_*` classes to obtain exact machine-bit placement. This is core binary-tooling data for assembler/disassembler/codegen correctness in the Hexagon backend.
- Risks: class names are opaque hashes, so semantic lookup by name alone is weak. Since operand widths and `Inst` slices must match exactly, generator or source mismatches can silently corrupt encodings. The heavy use of split immediates and overlapping naming conventions increases review difficulty. As a generated file, it should not be hand-edited.
- Study notes: treat this as a catalog of reusable encoding layouts. For research, focus on recurring packing motifs: scalar 3-register forms, predicate-controlled forms, vector/CVI forms, immediate-splitting patterns, and 16-bit compressed-style forms using `Rs16`/`Rd16`/`Rt16`. When studying one instruction, the key task is to identify which `Enc_*` it uses, then read only that class’s field-to-`Inst` mapping.
