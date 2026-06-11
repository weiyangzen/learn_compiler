# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIInstrInfo.td

Source group: `group-006457-f95bcf02894d`
Grouped report: `Docs/researches/groups/group-006457-f95bcf02894d_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIInstrInfo.td`

This TableGen source is the declarative backbone behind AMDGPU SI instruction metadata, operand parsing/printing, SelectionDAG node definitions, instruction-family mappings, and reusable VOP/VINTRP profile machinery. It does not define only instructions; it also defines the classification data and generated lookup tables that `SIInstrInfo.h/.cpp` consume.

Important symbols and configuration:
- `SIEncodingFamily` enumerates encoding families/subtarget columns for generated MC opcode mapping; the comment says it must stay in sync with `SIInstrInfo.cpp` and `getMCOpcodeGen`.
- `GFXGen` plus `GFX13Gen`, `GFX12Gen`, `GFX11Gen`, etc. package assembler predicates, decoder namespaces, suffixes, and encoding-family ids per generation.
- Numerous `SDNode`, `SDTypeProfile`, and `PatFrag` definitions describe AMDGPU-specific DAG nodes for buffer/tbuffer/sbuffer loads and stores, atomics, d16 loads, LDS/glue forms, prefetch, denorm mode, and MFMA optimizations.
- Operand/modeling infrastructure is extensive: custom operands (`SOPPBrTarget`, `SplitBarrier`, `SendMsg`, `SWaitCnt`, `DepCtr`), named-bit/int operands (`gds`, `Clamp`, `CPol`, `DMask`, `ByteSel`, wait fields), parser classes for bool regs and input modifiers, and many `SDNodeXForm` converters for immediate rewriting.
- The large `VOPProfile` family computes destination/source register operands, modifier operand types, asm strings, DPP/SDWA/VOP3 variants, extension availability, clamp/omod support, and packed/true16 behavior from a type tuple. `VOPProfile_True16` and `VOPProfile_Fake16` specialize true 16-bit vs fake16 encodings.
- Mapping tables such as `getVOPe64`, `getVOPe32`, `getSDWAOp`, `getDPPOp32`, `getMCOpcodeGen`, `getGlobalSaddrOp`, `getFlatScratchInst*`, `getVCMPXOpFromVCMP`, and VOPD tables are ABI/tooling relevant because they drive opcode translation across encodings and subtargets.

Dependencies visible here:
- Includes `SIInstrFormats.td`, `VIInstrFormats.td`, then later `SIInstructions.td`, `DSInstructions.td`, `MIMGInstructions.td`, so this file is a central coordinator rather than a leaf definition file.
- It relies on many preexisting TableGen classes/macros from LLVM backend infrastructure: `MnemonicAlias`, `PredicateControl`, `SDNode`, `ComplexPattern`, `InstrMapping`, `GenericTable`, `SearchIndex`, `RegisterOperand`, `OperandWithDefaultOps`, `PatFrag`, and target-specific register classes/operands defined elsewhere.

Integration role:
- This file generates instruction descriptors, asm parser/printer behavior, SelectionDAG patterns, and lookup tables consumed by C++ helpers such as opcode conversion and legality checks.
- It is the schema that aligns assembler syntax, machine instruction flags/operands, and DAG selection behavior across GPU generations.
- The VOP profile system reduces duplication for the massive matrix of scalar/vector, packed, DPP, SDWA, VOP3, VOP3P, true16/fake16, and modifier-bearing instruction variants.

Risks and maintenance hotspots:
- Multiple explicit “must be kept in sync” comments indicate fragile cross-file contracts, especially `SIEncodingFamily` and generated mapping columns.
- The profile/meta-programming layer is dense. Small changes to helpers like `getVOP3SrcForVT`, `getSrc0Mod`, `getHasSDWA`, or `VOPProfile` fields can silently affect many emitted instructions.
- True16/fake16 handling is subtle and duplicated across classes; the file even warns that some profile classes do not inherit from `VOPProfile_True16`, so edits must be mirrored manually.
- Operand parsing/printing rules mix syntax and encoding constraints; mistakes can create assembler/disassembler mismatches or allow invalid machine operands.
- Mapping tables for opcode conversion, scratch/global address mode transforms, MFMA/VOPD lookup, and cache policy extraction are critical generated metadata; stale rows can break legalization and pseudo expansion in non-obvious ways.

Study notes:
- Read top-down in layers: subtarget ids, DAG nodes/pattern fragments, operand definitions, immediate transforms, complex selectors, then VOP meta-classes and mapping tables.
- The most consequential part for understanding later generated instruction records is `VOPProfile`; it explains how operand classes, modifier operands, asm syntax, and extension availability are derived.
- The “glue” load/store/atomic patterns are notable because they encode M0-coupled local/region memory forms, which matters for DS/LDS selection.
- The generic tables near the end are key bridges into C++: they are likely queried by helpers declared in `SIInstrInfo.h` under `namespace AMDGPU`.
