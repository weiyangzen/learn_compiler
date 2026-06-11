# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonDepDecoders.inc

Source group: `group-006503-71c03ed920b3`
Grouped report: `Docs/researches/groups/group-006503-71c03ed920b3_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonDepDecoders.inc`
Purpose: generated immediate-decoder helpers for Hexagon disassembly.

Important symbols/configuration:
- Small static functions like `s6_0ImmDecoder`, `s31_1ImmDecoder`, `s30_2ImmDecoder`, etc.
- Each helper delegates to `signedDecoder<N>(MI, tmp, Decoder)` with a specific bit width and returns `MCDisassembler::Success`.
- Clang-only pragmas suppress `-Wunused-function` on generated helpers.

Dependencies/integration:
- Intended for inclusion into Hexagon MC disassembler sources.
- Depends on `MCInst`, `MCDisassembler`, and a `signedDecoder<N>` helper defined elsewhere in the including translation unit.

Integration role:
- Encodes declarative immediate-field semantics as concrete decoder entry points referenced by generated decode tables.
- The function names capture field width and left-shift/position conventions from the generator.

Risks:
- All helpers unconditionally return `Success`; any validation responsibility must live inside `signedDecoder` or the caller.
- Generated files like this are easy to misuse if the including TU does not provide the expected decoder templates/utilities.

Study notes:
- Treat this as generated ABI/tooling glue, not hand-maintained logic.
- The only real semantic content is the mapping from helper name to signed bit width passed into `signedDecoder`.
