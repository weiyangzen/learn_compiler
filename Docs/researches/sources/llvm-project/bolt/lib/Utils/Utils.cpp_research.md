# Research: sources/llvm-project/bolt/lib/Utils/Utils.cpp

## Purpose

`Utils.cpp` provides small shared helper functions for BOLT error reporting, symbol-name escaping, LTO-name normalization, DWARF expression decoding, and equality comparison of LLVM CFI instructions.

## Important APIs and Data Structures

- `report_error(StringRef, std::error_code)` and `report_error(StringRef, Error)` print fatal BOLT errors and exit.
- `check_error(std::error_code, StringRef)` and `check_error(Error, Twine)` forward failures to fatal reporting.
- `getEscapedName()` and `getUnescapedName()` add or remove backslash escapes for spaces and backslashes.
- `getCommonName()` strips or keeps known suffixes from symbol names.
- `getLTOCommonName()` recognizes LTO-style suffixes such as `.__uniq.`, `.lto_priv.`, `.constprop.`, and `.llvm.`.
- `readDWARFExpressionTargetReg()` decodes the target register from DWARF CFI expression bytes.
- `operator==(const MCCFIInstruction &, const MCCFIInstruction &)` compares CFI instruction payloads by operation kind.

## Control Flow

Fatal error helpers assert that an error is present, print a `BOLT-ERROR` diagnostic to `errs()`, and terminate with `exit(1)`. `check_error()` variants return immediately on success and dispatch error payloads on failure. Name helpers perform single-pass string edits. Common-name lookup scans suffixes in order and returns the prefix with optional suffix preservation.

DWARF expression register decoding reads the first byte as a CFI expression opcode, ignores `DW_CFA_def_cfa_expression`, asserts valid expression opcodes and length, and uses ULEB128 decoding to return the encoded register. The CFI equality operator switches on the operation and compares only the fields meaningful for that operation.

## Dependencies

This file depends on `bolt/Utils/Utils.h`, LLVM DWARF constants, `MCDwarf` CFI instruction definitions, LLVM LEB128 decoding, and LLVM raw output streams.

## Integration Points

The helpers are used across BOLT utilities and passes for consistent fatal diagnostics, symbol naming, LTO duplicate-name handling, debug-frame processing, and CFI deduplication or comparison. The equality operator lives in namespace `llvm`, making it available to code comparing `MCCFIInstruction` objects.

## Risks

The error helpers terminate the process, so callers must not use them for recoverable conditions. `getUnescapedName()` removes every backslash without validating escape intent. `readDWARFExpressionTargetReg()` assumes non-empty expression bytes and asserts on unexpected opcodes, so malformed debug data can become a debug-build assertion. CFI equality must track LLVM's `MCCFIInstruction` operation set; new operations default to unequal until explicitly handled.

## Test and Build Signals

Build signals include successful compilation against current LLVM DWARF and MC CFI APIs. Test signals include unit coverage for error formatting, name escaping round trips, LTO suffix stripping, DWARF expression register decoding, and CFI equality across restore, offset, register, escape, remember/restore-state, and CFA-adjustment operations.
