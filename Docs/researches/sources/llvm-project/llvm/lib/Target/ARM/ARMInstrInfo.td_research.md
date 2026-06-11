# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMInstrInfo.td

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/ARM/ARMInstrInfo.td`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/ARM/ARMInstrInfo.td/chunk-2b28bb4e6b7f-00001-of-00002_research.md` |
| 2 | 262144-263221 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/ARM/ARMInstrInfo.td/chunk-2b28bb4e6b7f-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-2b28bb4e6b7f-00001-of-00002`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMInstrInfo.td`

This TableGen file is the central ARM target instruction description for LLVM. In this chunk it defines ARM-specific SelectionDAG nodes, operand classes, addressing modes, instruction multiclasses, concrete ARM-mode instructions, pseudo-instructions, lowering patterns, assembler aliases, and includes for Thumb, Thumb2, VFP, NEON, MVE, and CDE sub-descriptions.

Important symbols include `ARMISD::*` SDNodes such as `CALL`, `RET_GLUE`, `BRCOND`, `CMP`, `PIC_ADD`, `THREAD_POINTER`, saturation, memcpy/byval, EH SjLj, atomic/exclusive access, and Windows-specific stack/divide checks. Type profiles like `SDT_ARMCMov`, `SDT_ARMCmp`, `SDTBinaryArithWithFlags`, and `SDT_LongMac` constrain DAG operands/results, especially CPSR/flags behavior. Condition-code leaves `ARMCC*` and `ARMVCC*` map integer constants to backend condition predicates.

The operand section is ABI- and assembler-critical. It defines branch/call targets, register lists, coprocessor operands, immediate ranges, modified immediates, bitfield masks, shifter operands, and many memory addressing modes: `addrmode_imm12`, `ldst_so_reg`, `addrmode3`, `addrmode5`, `addrmode6`, post-index forms, PC-relative forms, and aligned NEON/MVE variants. These operands bind TableGen records to C++ parser, encoder, decoder, and printer hooks such as `getARMBranchTargetOpValue`, `DecodeAddrMode3Instruction`, `parseModImm`, `printAddrModeImm12Operand`, and many more.

The instruction definitions cover major ARM-state ISA families visible in this chunk: miscellaneous/system operations (`HINT`, `BKPT`, `HLT`, `CPS`, barriers), control flow (`BX`, `BL`, `BLX`, `Bcc`, tail-call pseudos, jump-table pseudos), loads/stores including indexed and multiple forms, moves and large-immediate materialization, sign/zero extension, arithmetic and flag-setting operations, bitfield operations, multiply/DSP instructions, division, CRC, atomics/exclusive accesses, coprocessor transfers, special-register moves, TLS, SjLj exception handling, speculation barriers, cmpxchg pseudos, KCFI checks, and Windows SEH pseudos. Many definitions encode exact instruction bits with `Inst{...}` assignments and annotate scheduling via `Sched<[...]>`.

Integration-wise, this file is consumed by TableGen to generate instruction enums, encoders/decoders, asm parser/printer tables, instruction selection patterns, scheduling metadata, and pseudo-expansion hooks for the ARM backend. It depends heavily on records and classes from included files, especially `ARMInstrFormats.td`, and on target features/predicates such as `IsARM`, `HasV6`, `HasV7`, `HasV6T2`, `HasV5TE`, `HasDB`, `HasV8`, `UseMovt`, `DontUseMovt`, `SLSBLRMitigation`, and many others defined outside this chunk.

Risks are mostly correctness-sensitive backend risks. Small mistakes in bit encodings, operand constraints, `Requires<>` feature gating, register classes, early-clobber constraints, `mayLoad`/`mayStore`/`hasSideEffects`, or decoder/parser hooks can cause wrong code generation, assembler/disassembler mismatches, register-allocation failures, or invalid encodings. Flag handling is especially delicate: pseudo instructions like `ADDS`, `SUBS`, `ADC`, `SBC`, compare nodes, conditional moves, and CPSR-def/use annotations rely on post-isel hooks and liveness. Atomic and exclusive-access patterns also depend on memory ordering predicates and must not be weakened accidentally.

Study notes: read this file as a TableGen bridge between ISA encoding, assembly syntax, and LLVM DAG selection. The reusable multiclasses such as `AsI1_bin_irs`, `AI1_cmp_irs`, `AI_ldr1`, `AI2_ldridx`, `AI2_stridx`, and `arm_ldst_mult` are the best entry points because they explain how many concrete instructions are generated. Pay attention to comments marked `FIXME`; they document known modeling compromises around aliases, optional operands, pseudos, and complex addressing operands. This chunk ends mid-definition in the Windows unwind pseudo section, so any notes about later SEH records or remaining file content would require the next chunk.

### Chunk 2: `chunk-2b28bb4e6b7f-00002-of-00002`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMInstrInfo.td`

This chunk defines ARM target pseudo-instructions in LLVM TableGen, primarily for Windows SEH/unwind and C++ exception handling control flow.

**Purpose**
These are `PseudoInst` definitions, meaning they are compiler-internal instructions used during code generation rather than direct ARM machine opcodes. The visible SEH pseudos model unwind/prolog/epilog annotations, while `CLEANUPRET` and `CATCHRET` model exception-handling terminators.

**Important Symbols**
- `SEH_SaveFRegs`: pseudo with immediate operands `$first`, `$last`; likely records a saved floating-register range.
- `SEH_SaveLR`: pseudo with immediate `$offst`; marked `isTerminator = 1`.
- `SEH_Nop`: pseudo with immediate `$wide`.
- `SEH_Nop_Ret`: pseudo with immediate `$wide`; marked `isTerminator = 1`.
- `SEH_PrologEnd`: pseudo marking end of prolog.
- `SEH_EpilogStart`: pseudo marking start of epilog.
- `SEH_EpilogEnd`: pseudo marked `isTerminator = 1`.
- `CLEANUPRET`: pseudo return/barrier terminator matched from DAG pattern `[(cleanupret bb)]`.
- `CATCHRET`: pseudo return/barrier terminator with destination/source branch targets, matched from `[(catchret bb:$dst, bb:$src)]`.

**Configuration / Flags**
The exception pseudos are defined under:

```tablegen
let isTerminator = 1, isReturn = 1, isBarrier = 1,
    isCodeGenOnly = 1, hasNoSchedulingInfo = 1 in { ... }
```

This makes them terminal control-flow instructions, return-like, non-fallthrough barriers, unavailable to assembly as real ISA instructions, and exempt from scheduling model requirements.

Several SEH pseudos are individually marked `isTerminator = 1`, indicating they affect machine basic block termination even though they are not real hardware instructions.

**Dependencies**
Visible dependencies are TableGen classes/types and pattern operands:
- `PseudoInst`
- `Sched<[]>`
- `NoItinerary`
- `i32imm`
- `arm_br_target`
- SelectionDAG pattern nodes: `cleanupret`, `catchret`, `bb`

These symbols must be defined elsewhere in LLVM TableGen infrastructure or ARM target descriptions.

**Integration Role**
This file contributes ARM instruction definitions consumed by LLVM TableGen to generate instruction enums, descriptors, pattern matchers, and codegen metadata. The pseudos here let later ARM backend passes represent SEH unwind boundaries and exception-control transfers in the machine instruction stream before final emission/lowering.

**Risks**
- Incorrect `isTerminator`, `isReturn`, or `isBarrier` flags can corrupt CFG reasoning, block layout, liveness, or fallthrough handling.
- Operand type mismatches for `CATCHRET` branch targets could break instruction selection or verifier expectations.
- SEH pseudos with terminator behavior need careful placement; if emitted or lowered incorrectly, unwind metadata or epilog/prolog recognition may be wrong.

**Study Notes**
This chunk is TableGen, not executable C++. The key thing to study is how pseudo-instruction metadata drives backend behavior: scheduling is disabled, real encoding is absent, and semantic flags communicate control-flow meaning to machine-level LLVM passes.
