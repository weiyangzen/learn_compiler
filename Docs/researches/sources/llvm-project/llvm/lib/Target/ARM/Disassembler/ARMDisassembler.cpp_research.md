# Research: sources/llvm-project/llvm/lib/Target/ARM/Disassembler/ARMDisassembler.cpp

Source group: `group-006487-7f976e9719ce`
Grouped report: `Docs/researches/groups/group-006487-7f976e9719ce_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/Disassembler/ARMDisassembler.cpp`
Purpose: implements ARM/Thumb disassembly from raw bytes to `MCInst`, including register/operand decoding, instruction-family-specific validation, IT/VPT predicate-state tracking, symbolic branch/immediate handling, and target registration.

Important symbols and behavior:
- `ITStatus` and `VPTStatus` maintain Thumb IT-block and MVE VPT-block execution context across successive instructions. They are mutable state inside `ARMDisassembler`.
- `ARMDisassembler` subclasses `MCDisassembler`, owns `MCInstrInfo`, chooses instruction endianness from subtarget features, and dispatches between `getARMInstruction` and `getThumbInstruction`.
- Large families of `Decode*` helpers convert bitfields to MC operands and encode architecture rules:
  - Register class decoders for GPR, SPR/DPR/QPR, paired registers, MVE Q registers, special pseudo-classes.
  - Addressing-mode decoders using `ARM_AM` helpers from `ARMAddressingModes.h`.
  - Specialized decoders for coprocessor ops, loads/stores, VFP/NEON/MVE vector instructions, predication, barriers, system-register transfers, branch targets, Thumb IT/VPT, and low-overhead loop instructions.
- `tryAddingSymbolicOperand` and `tryAddingPcLoadReferenceComment` integrate with `MCDisassembler` symbolic-disassembly callbacks so immediates can become expressions/comments instead of raw integers.
- `checkDecodedInstruction` applies post-decode architectural checks that the generated tables do not enforce cleanly.
- `suggestBytesToSkip` is recovery logic: ARM always skips 4 bytes on failure; Thumb heuristically skips 2 or 4 based on the upcoming halfword.
- `LLVMInitializeARMDisassembler()` registers disassemblers for ARM/Thumb little- and big-endian targets.

Dependencies:
- Consumes ARM target metadata from `ARMBaseInstrInfo.h`, `ARMBaseInfo.h`, `ARMMCTargetDesc.h`, `ARMTargetInfo.h`, and `Utils/ARMBaseInfo.h`.
- Relies heavily on LLVM MC infrastructure: `MCInst`, `MCInstrInfo`, `MCDecoder`, `MCDisassembler`, `TargetRegistry`.
- Includes generated decode tables via `ARMGenDisassemblerTables.inc`; the runtime logic here is layered on top of TableGen-generated primary decode tables.

Integration role:
- This is the runtime decode engine for ARM machine code in LLVM’s MC layer.
- It bridges generated decoder tables and architecture-specific semantic checks, ensuring printed instructions are structurally correct and flagged `SoftFail` when encodings are architecturally unpredictable but still decodable.
- Thumb mode handling is especially stateful: IT/VPT context affects predicates of subsequent instructions, and certain shared ARM/Thumb encodings require post-pass predicate rewrites (`UpdateThumbPredicate`).

Risks:
- The file is high-complexity and stateful. `ITBlock`/`VPTBlock` mutation means decode order matters; failure paths must carefully advance or preserve state to avoid desynchronizing subsequent Thumb instructions.
- Many decoders classify bad encodings as `SoftFail` rather than `Fail`; tooling that ignores this distinction may mis-handle undefined/unpredictable instructions.
- Operand count is validated at runtime against `MCInstrDesc`, and mismatches trigger `reportFatalInternalError`; generated-table changes can therefore convert subtle decode bugs into hard crashes.
- Architecture feature gating is scattered across many helpers. Feature regressions can arise if a decode helper is reused under a new opcode without matching capability checks.
- The implementation mixes ARM, Thumb, VFP, NEON, crypto, coprocessor, and MVE decode paths; local edits can have broad decode-order consequences because `getARMInstruction`/`getThumbInstruction` try multiple decoder tables in sequence.

Study notes:
- Best read top-down as three layers: state/context (`ITStatus`, `VPTStatus`, `ARMDisassembler`), operand decoders (`Decode*Operand` and register classes), then full instruction-family decoders and final dispatch.
- Generated tables do primary opcode recognition; the manual C++ code is mostly operand materialization, validation, ambiguity resolution, and predicate-context repair.
- The Thumb path is the most subtle part: shared encodings, IT/VPT interaction, and decode-table ordering are central to correctness.
