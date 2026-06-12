# Research: sources/llvm-project/lldb/include/lldb/Core/Disassembler.h

## Purpose
`Disassembler.h` defines LLDB's disassembly abstraction: individual decoded instructions, lists of instructions, pseudo-instructions, plugin-backed disassemblers, operand matchers, and variable annotation support for disassembly output.

## Important APIs/Data Structures
`Instruction` owns an `Address`, `Opcode`, cached mnemonic/operand/comment strings, an address class, and virtual hooks for decoding, branch/load/barrier/authentication classification, operand parsing, and emulation. `Instruction::Operand` represents register, immediate, dereference, sum, and product operand trees. `InstructionList` stores `InstructionSP` entries and supports branch/address lookup. `Disassembler` is a `PluginInterface` with static plugin discovery and disassembly entry points. `VariableAnnotation` and `VariableAnnotator` track variable liveness events per instruction.

## Control Flow
Clients find a disassembler plugin for an `ArchSpec`, decode bytes or target ranges into an `InstructionList`, and print via `PrintInstructions` or `Instruction::Dump`. Instruction text is lazily computed on first mnemonic/operand/comment access. Mixed source/assembly output uses `SourceLine` tracking and elision helpers.

## Dependencies
The header depends on core address/opcode/emulation/format APIs, target execution context, symbol line entries, `StructuredData`, `ArchSpec`, and LLVM containers.

## Integration Points
Disassemblers are registered through `PluginManager`. Instructions can invoke `EmulateInstruction` callbacks, feed SBInstruction structured data, and cooperate with debugger address formatting and source managers.

## Risks
Lazy cached strings can become stale if an instruction's context-dependent rendering changes after first access. Plugin flavor handling is intentionally lax, so callers needing strict validation must call `FlavorValidForArchSpec`.

## Test/Build Signals
Tests should cover plugin selection, byte decoding, instruction dumping options, branch lookup, operand parsing/matching, mixed source rendering, and variable annotations. Architecture plugin build breaks usually surface through pure virtual decode/classification methods.
