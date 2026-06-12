# Research: sources/llvm-project/bolt/lib/Passes/AsmDump.cpp

## Purpose
`AsmDump.cpp` implements `AsmDumpPass`, which emits selected `BinaryFunction` objects as standalone assembly files. The dump includes function body instructions, CFI, profile FDATA comments, referenced jump-table data, referenced binary-data labels, and stubs for direct function callees.

## Important APIs/Data Structures
- `AsmDumpPass::runOnFunctions(BinaryContext &BC)` iterates all binary functions.
- `dumpFunction(const BinaryFunction &BF)` owns file creation and assembly emission.
- `dumpCFI`, `dumpTargetFunctionStub`, `dumpJumpTableSymbols`, and `dumpBinaryDataSymbols` emit specialized records.
- `AsmPrinter`, `MCStreamer`, `MCAsmBackend`, `MCInstPrinter`, and `TargetMachine` provide LLVM MC assembly output.
- Local sets `BDReferences` and `CallReferences` collect data and call targets discovered from operands.

## Control Flow
The pass filters with `opts::shouldPrint`. It creates the output directory if `-asm-dump` names one, sanitizes the function print name into a `.s` filename, creates an independent MC context/emitter, and emits function directives. It walks layout blocks, emits labels, CFI pseudos, ordinary instructions through the instruction printer, and FDATA comments for entry and branch counts. After the function, it emits `.size`, callee stubs, jump tables, and referenced binary-data labels.

## Dependencies
The file depends on BOLT function/layout/profile APIs, symbol and binary-data lookup in `BinaryContext`, target MC creation through `TargetRegistry`, LLVM file-system helpers, and target CFI support through `AsmPrinter`.

## Integration Points
`AsmDumpPass` is diagnostic/export oriented. It integrates with BOLT print filtering, profile handling, jump-table representation, and function symbol mapping. It uses a local MC context to avoid polluting the main emission context.

## Risks
- Unsupported CFI operations `remember_state` and `restore_state` are skipped, so dumps may not fully round-trip complex unwind state.
- Only symbol-ref operands are tracked for data/call references.
- The dump is textual and diagnostic; it may require assembler/linker context not emitted here.
- File creation errors are reported but do not fail the whole pass.

## Test/Build Signals
Tests should validate per-function `.s` creation, directory creation errors, CFI emission/skipping warnings, FDATA comments, jump-table output, function stubs, and binary-data labels. Build coverage is via `LLVMBOLTPasses` with LLVM `AsmPrinter`, `MC`, and target components.
