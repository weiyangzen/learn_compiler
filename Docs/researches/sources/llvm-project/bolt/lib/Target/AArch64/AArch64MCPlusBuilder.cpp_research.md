# Research: sources/llvm-project/bolt/lib/Target/AArch64/AArch64MCPlusBuilder.cpp

## Purpose
This file implements BOLT's AArch64 `MCPlusBuilder`. It supplies AArch64-specific instruction classification, symbolic-expression handling, branch rewriting, relocation policy, jump-table and PLT analysis, pointer-authentication and BTI support, instrumentation code generation, address materialization, veneer matching, and small memcpy inlining.

## Important APIs/Data Structures
`AArch64MCPlusBuilder` derives from `MCPlusBuilder` and exports the factory `createAArch64MCPlusBuilder()`. It creates `AArch64MCSymbolizer` instances through `createTargetSymbolizer()`. Register and ABI helpers include `getStackPointer()`, `getFramePointer()`, `getFlagsReg()`, `getTrustedLiveInRegs()`, `getIntArgRegister()`, `getRegsUsedAsParams()`, `getCalleeSavedRegs()`, `getDefaultLiveOut()`, `getGPRegs()`, and `removeNonScavengeableRegs()`.

Instruction APIs cover calls, tail calls, returns, direct and indirect branches, traps, no-ops, loads, stores, stack access, PC-relative operands, ADR/ADRP, MOVW, clean-register-zeroing idioms, exclusive accesses, and branch condition reversal. Symbol APIs include `getTargetExprFor()`, `getTargetSymbol()`, `getTargetAddend()`, `replaceImmWithSymbolRef()`, and `createRelocation()`.

Specialized subsystems include pointer authentication helpers (`getWrittenAuthenticatedReg()`, `getSignedReg()`, `getAuthCheckedReg()`), BTI helpers (`createBTI()`, `isBTILandingPad()`, `insertBTI()`, `applyBTIFixupCommon()`), jump-table/PLT analysis (`computeLocalUDChain()`, `analyzeIndirectBranchFragment()`, `analyzePLTEntry()`), instrumentation snippets (`createInstrCounterIncrFunc()`, `createInstrIncMemory()`, indirect-call handler generation), and memcpy helpers (`findMemcpySizeInBytes()`, `createInlineMemcpy()`).

## Control Flow
The builder is organized around small opcode predicates and synthesis routines. CFG construction calls `analyzeBranch()`, which scans backward over terminators while ignoring pseudos and no-ops. Conditional branch reversal maps AArch64 branch opcodes to inverted forms, sometimes swapping operands or adjusting immediates for compare-and-branch instructions whose encodings do not cover every inverse directly.

PC-relative and relocation handling flows through `hasPCRelOperand()`, `evaluateAArch64MemoryOperand()`, `getTargetExprFor()`, and `replaceImmWithSymbolRef()`. ADRP is intentionally excluded from generic PC-relative processing because its operand is only a page reference. `materializeAddress()` emits `ADRP` plus `ADDXri` with the appropriate low-12 relocation. `undoAdrpAddRelaxation()` and `createAdrpLdr()` rebuild multi-instruction forms from relaxed instructions.

Indirect branch analysis builds a local use-def chain, then recognizes AArch64 jump-table patterns rooted at `BR`. PLT analysis similarly follows `BR` back to an `LDRXui` and `ADRP` to compute the GOT entry address. Veneer matching recognizes linker-generated `ADRP; ADD; BR` and absolute long veneer patterns.

BTI fixup dispatches from a target symbol or stub target to common logic. It patches PLT entries when possible, patches ignored or CFG-less function entries if the first instruction is a no-op, or inserts/updates BTI instructions at basic-block starts. Pointer-authentication helpers identify sign/authenticate/check sequences and distinguish internally authenticated returns or branches.

Instrumentation generation emits counter increments either with LSE atomics or through an injected exclusive-load/store helper when `-no-lse-atomics` is set. Indirect-call instrumentation saves registers, materializes handler addresses and call-site IDs, calls the handler, restores state, and resumes the original target call.

## Dependencies
This file depends on AArch64 target headers (`AArch64ExpandImm`, `AArch64InstrInfo`, addressing modes, fixup kinds, MC target descriptors, base info), the local `AArch64MCSymbolizer`, BOLT core classes (`BinaryBasicBlock`, `BinaryFunction`, `MCInstUtils`, `MCPlusBuilder`), and LLVM MC/disassembler/instruction/register/subtarget support. It uses ELF relocation constants, command-line options, data extraction, debug logging, and target-generated opcode/register metadata.

## Integration Points
The factory function connects this builder to BOLT's target-selection machinery. The builder is central to AArch64 CFG construction, relocation preservation, code emission, branch relaxation, instrumentation insertion, security hardening with BTI and pointer authentication, PLT processing, and optimized runtime helper generation. It also coordinates with `AArch64MCSymbolizer` for relocation-aware symbolic operands and with `BinaryContext` for injected functions and instruction patches.

## Risks
The file encodes many opcode lists manually for loads, stores, branches, pointer-authentication instructions, and relocations; target ISA changes can make those lists incomplete. Several unsupported or unexpected cases call `exit(1)` or `llvm_unreachable()`. Jump-table recognition is pattern-based and can fail for split, hoisted, static, or less common table forms. BTI patching assumes available no-ops in some PLT and CFG-less entry cases and emits hard errors otherwise. Non-LSE instrumentation requires `createInstrCounterIncrFunc()` to run before snippets use `InstrCounterIncrFunc`. Scratch-register choices such as `X16`, `X17`, `X0`, `X1`, and vector registers in memcpy snippets must stay valid for each insertion context.

## Test/Build Signals
Build signals include successful compilation of `LLVMBOLTTargetAArch64` with generated AArch64 target metadata and linkage against BOLT core/utils plus LLVM MC/disassembler components. Behavioral tests should cover branch analysis and reversal, ADR/ADRP relocation expression handling, GOT and TLS relocation classes, PLT and veneer recognition, jump-table CFG recovery, BTI insertion for functions, blocks, and PLT entries, pointer-authentication check detection, LSE and non-LSE counter increments, indirect-call instrumentation, address materialization, and memcpy inlining for known sizes from 1 to 64 bytes. Error-path tests should cover missing BTI patch space, unsupported relocation types, and unrecognized branch forms.
