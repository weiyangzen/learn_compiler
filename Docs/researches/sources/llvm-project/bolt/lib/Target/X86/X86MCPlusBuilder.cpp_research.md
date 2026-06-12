# Research: sources/llvm-project/bolt/lib/Target/X86/X86MCPlusBuilder.cpp

## Purpose

`X86MCPlusBuilder.cpp` implements BOLT's X86-specific `MCPlusBuilder`. It is the target adapter that lets BOLT inspect, classify, rewrite, relax, instrument, and synthesize X86 `MCInst` sequences while preserving BOLT annotations such as tail calls, jump tables, EH metadata, and instrumentation metadata.

## Important APIs and Data Structures

- `createX86MCPlusBuilder()` constructs the concrete builder for the X86 target.
- `X86MCPlusBuilder` overrides the generic `MCPlusBuilder` contract for branch analysis, stack access recognition, register sets, relocation creation, instruction synthesis, indirect branch analysis, call promotion, and instrumentation snippets.
- Local helpers include `createIncMemory()`, `isMOVSX64rm32()`, `isADD64rr()`, and `isADDri()`.
- Matcher classes such as `IndJmpMatcherFrag1`, `IndJmpMatcherFrag2`, `LoadMatcherFrag1`, `AddMatcher`, and `LEAMatcher` provide pattern-matching building blocks for instruction-window analysis.
- `X86MemOperand` values returned by `evaluateX86MemoryOperand()` normalize X86 memory operands into base, scale, index, displacement, expression, and segment fields.
- The file uses X86 opcodes and condition codes from generated target tables (`X86GenInstrInfo.inc`) and maps LLVM fixup sizes to ELF relocation kinds in `createRelocation()`.

## Control Flow

The builder starts with instruction classification helpers: branches, calls, no-ops, prefixes, `rep`, pushes, pops, stack adjustments, moves, loads, stores, red-zone-sensitive stack access, and unsupported opcodes. Most classification paths decode an opcode, query `MCInstrDesc`, or inspect the canonical X86 memory-operand layout.

Branch processing is bottom-up. `analyzeBranch()` walks backward over a block terminator sequence, ignores pseudo instructions, records unconditional branch targets, and recognizes at most one conditional branch. Branch creation and mutation helpers then synthesize short or long `JMP`/`JCC`/`CALL` instructions, reverse condition codes, replace targets, and canonicalize conditions.

Indirect control-flow analysis first finds the memory instruction that provides the branch target, then classifies the form as a normal jump table, fixed branch, PIC jump table, or unknown. PIC jump-table detection follows the `lea`/`movslq`/`add`/`jmp` pattern and returns the memory-location instruction plus optional fixed-entry load instruction. Virtual-method analysis scans backward from an indirect call or jump to detect common vtable load forms.

Rewrite helpers transform instructions in place: memory operands can become immediates or registers, registers can become immediates or other registers, stack memory moves can become pushes/pops, tail calls can become jumps or calls, and instructions can be shortened when encodings allow. Instrumentation helpers create locked counter increments, indirect-call trampolines, indirect-call handler entry/exit blocks, runtime getter stubs, symbol trampolines, indirect-call promotion blocks, and jump-table promotion blocks.

## Dependencies

This file depends on LLVM MC APIs (`MCInst`, `MCOperand`, `MCContext`, `MCInstrInfo`, `MCRegisterInfo`, `MCSubtargetInfo`), X86 target descriptions (`X86BaseInfo`, `X86EncodingOptimization`, generated instruction info), BOLT core abstractions (`MCPlus`, `MCPlusBuilder`, annotations, relocation model), ELF relocation constants, and `X86MCSymbolizer`.

## Integration Points

The builder is registered through `createX86MCPlusBuilder()` and consumed by BOLT analysis, rewriting, instrumentation, branch relaxation, jump-table recovery, indirect-call promotion, and binary emission. It creates the target symbolizer used by disassembly, emits references to runtime symbols such as `__bolt_instr_locations`, `__bolt_num_counters`, `__bolt_instr_tables`, and handler trampolines, and encodes the X86-specific assumptions used by BOLT passes that operate through the generic `MCPlusBuilder` interface.

## Risks

Instruction rewriting is sensitive to X86 operand order, implicit operands, register aliases, REX restrictions, address-size prefixes, and immediate sign-extension rules. Jump-table and virtual-call recognition are heuristic and can miss optimized forms or misclassify unusual code if register-def tracking is incomplete. Instrumentation sequences manipulate the stack and flags and must preserve red-zone behavior, tail-call annotations, and original indirect-call target evaluation. Relocation creation must keep PC-relative addends consistent with LLVM fixup semantics, or emitted binaries can branch or load from wrong addresses.

## Test and Build Signals

Build signals include successful compilation of the BOLT X86 target library against generated X86 instruction tables. Functional signals include BOLT tests for branch relaxation, relocation emission, jump-table discovery, stack-access rewriting, indirect-call instrumentation, indirect-call promotion, and emitted binary execution. Runtime profile tests should verify that synthesized counter increments and indirect-call handler sequences preserve program state and produce valid fdata.
