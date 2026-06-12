# Research: sources/llvm-project/bolt/lib/Core/BinaryContext.cpp

## Purpose

`BinaryContext.cpp` implements BOLT's central binary model. It creates target MC infrastructure, owns sections/functions/data objects/jump tables/debug state, resolves addresses and symbols, processes interprocedural references, manages relocations, emits diagnostics, computes emitted sizes, and translates debug address ranges after rewriting.

## Important APIs and Data Structures

- `BOLTError`, `createNonFatalBOLTError()`, `createFatalBOLTError()`, and `logBOLTErrorsAndQuitOnFatal()` model fatal and nonfatal BOLT errors.
- `createBinaryContext()` initializes target registry objects, MC context, disassembler, code emitter, instruction analysis/printer, assembler backend, code model, filename, PIC/fixed-address state, and LSDA encoding.
- Object APIs include `registerNameAtAddress()`, `getOrCreateGlobalSymbol()`, `createBinaryFunction()`, `setBinaryDataSize()`, `generateSymbolHashes()`, object-nesting validation, and hole fixing.
- Jump-table APIs include `analyzeMemoryAt()`, `analyzeJumpTable()`, `getOrCreateJumpTable()`, `duplicateJumpTable()`, `populateJumpTables()`, and `deleteJumpTable()`.
- Section/relocation APIs register, update, rename, deregister, query, and relocate sections.
- Debug APIs preprocess DWARF/DWO info, line tables, compile units, file names, and translated address ranges.

## Control Flow

The context is created from target triple and feature data, then populated by the rewrite instance with sections, symbols, functions, relocations, and profile/debug data. Address references are resolved to function entry labels, jump tables, binary data, constant islands, veneers, or generated symbols. Later passes update padding, fragments, symbol tables, debug info, and section output state. Emission sizing uses an isolated MC context and object streamer to lay out function fragments without permanently mutating the main assembler.

## Dependencies

The implementation depends on LLVM target/MC/disassembler/object/DWARF APIs, BOLT `BinaryFunction`, `BinarySection`, `BinaryData`, jump tables, relocation records, command-line options, CFI/debug helpers, and journaling streams.

## Integration Points

`RewriteInstance` relies on `BinaryContext` for nearly all shared state. Passes, profile readers/writers, metadata rewriters, runtime libraries, linkers, and debug rewriting all use its function, section, symbol, relocation, and target services.

## Risks

Many helpers assume prior pipeline state such as registered sections, known relocations, or disassembled functions. Jump-table recognition is heuristic and architecture-specific. Object nesting and holes must be correct for safe data movement. Debug preprocessing can fail on missing DWO files. Address-reference handling can mark functions ignored if invalid control flow is found. Temporary emission must clean symbol fragments/registration to avoid corrupting later real emission.

## Test and Build Signals

Build signals include target-specific compilation for x86-64, AArch64, and RISC-V. Behavioral signals include valid section maps, symbol registration without collisions, jump-table discovery, relocation lookup/removal, debug CU/file preprocessing, correct emitted-size calculation, preserved instruction encoding, accurate hot thresholds, and successful rewritten binaries across relocation and non-relocation modes.
