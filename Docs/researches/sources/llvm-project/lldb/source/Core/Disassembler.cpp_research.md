# Research: sources/llvm-project/lldb/source/Core/Disassembler.cpp

## Purpose
`Disassembler.cpp` implements LLDB's disassembly coordination layer, instruction list management, instruction dumping/emulation helpers, pseudo-instruction support, variable-location annotations, and operand matcher utilities. Architecture-specific decoding is delegated to disassembler plugins.

## Important APIs/Data Structures
- `Disassembler::FindPlugin` and `FindPluginForTarget` select plugin implementations through `PluginManager`, target flavor, CPU, and feature settings.
- `DisassembleRange`, `DisassembleBytes`, and `Disassemble` are high-level entry points for range, raw-byte, and debugger-command disassembly.
- `PrintInstructions` formats decoded instructions, optionally interleaving source and assembly.
- `VariableAnnotator` tracks live variable locations across instructions and emits string or structured annotations.
- `Instruction` owns address/opcode behavior, dumping, emulation testing, emulation callbacks, and structured variable annotations.
- `InstructionList` stores `InstructionSP` objects and supports lookup by index/address, byte-size accounting, dumping, and branch search.
- `PseudoInstruction` provides a simple non-branching instruction with externally supplied opcode/description.
- `Instruction::Operand` builders and `OperandMatchers` provide structured operand construction and predicate helpers.

## Control Flow
Plugin lookup tries a named plugin first, otherwise iterates registered callbacks. Address-based disassembly resolves raw addresses through the target, reads target memory or file-backed bytes, decodes via the selected plugin, then prints. WebAssembly disassembly skips binary-format local declaration bytes in function prologues before reading instructions. `PrintInstructions` makes a first pass to resolve symbol contexts, compute address-column width, and collect source lines for mixed mode; later output uses debugger disassembly format settings, source manager context, current PC, opcode bytes, and optional control-flow/source data.

Variable annotation resolves the instruction's module, function, and block, gathers non-artificial variables in scope, asks each DWARF location list for the expression active at the instruction file address, dumps a brief location using ABI register names when possible, diffs against the previous live-variable map, and emits start/change/end annotations. Instruction emulation locates an `EmulateInstruction` plugin, installs callbacks, sets the opcode/address, and evaluates.

## Dependencies
The file depends on Core address/module/source/debugger types, symbol objects (`Function`, `Symbol`, `SymbolContext`, `Variable`, `Block`), target/process/thread/frame/ABI APIs, `PluginManager`, `EmulateInstruction`, `DataExtractor`, `OptionValue` parsing classes, regular expressions, timers, and LLVM target triples.

## Integration Points
The command layer calls `Disassembler::Disassemble` for user-facing disassembly. `DumpDataExtractor.cpp` uses disassembler plugins for `eFormatInstruction`. Target settings provide disassembly flavor/CPU/features and step-avoid regex. Source display integrates through `SourceManager`. Variable annotations integrate DWARF expression data and structured-data output for clients. Architecture plugins implement actual instruction decode and classification.

## Risks
This file sits across source, symbol, target-memory, and plugin boundaries, so failures can appear as missing output rather than hard errors. Mixed source/assembly mode has complex elision and context rules. Variable annotations depend on valid file addresses, function ranges, DWARF location entries, and ABI register naming; gaps produce no annotations or undef transitions. The `GetMaxOpcocdeByteSize` spelling is part of the current API. Option dictionary parsing for emulation test files is custom and sensitive to input shape.

## Test/Build Signals
Signals include disassembly command tests by architecture/plugin, byte and range disassembly tests, mixed source/assembly output tests, current-PC formatting, source elision via step-avoid regex, wasm prologue skipping, branch lookup in `InstructionList`, instruction emulation test-file parsing, structured variable annotations, and operand matcher behavior. Build coverage must include architecture plugin registration and all symbol/target dependencies.
