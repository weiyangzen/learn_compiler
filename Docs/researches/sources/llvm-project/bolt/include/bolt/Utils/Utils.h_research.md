# Research: sources/llvm-project/bolt/include/bolt/Utils/Utils.h

## Purpose

`Utils.h` declares common BOLT utility helpers for error handling, memory clearing, symbol-name escaping, common-name extraction, LTO-name normalization, DWARF-expression inspection, and CFI instruction comparison.

## Important APIs and Data Structures

- `clearList(T &List)` frees container memory by swapping with a temporary.
- `report_error()` overloads report `std::error_code` and LLVM `Error`.
- `check_error()` overloads report and terminate or enforce successful errors.
- `getEscapedName()` and `getUnescapedName()` convert names with whitespace/backslash escaping.
- `getCommonName()` extracts a suffix-based common prefix, optionally preserving the suffix.
- `getLTOCommonName()` normalizes LTO-generated names such as `.lto_priv.` and `.constprop.` families.
- `readDWARFExpressionTargetReg()` extracts the register targeted by a DWARF expression, returning none for CFA definitions.
- `operator==` compares `MCCFIInstruction` values.

## Control Flow

Most helpers are called directly by consumers. Name helpers transform strings before matching or emitting. Error helpers provide common fatal/nonfatal reporting behavior. LTO common-name extraction feeds profile matching where exact names are unstable. DWARF-expression parsing supports debug/unwind metadata interpretation.

## Dependencies

The header depends on LLVM `StringRef`, `Twine`, `Error`, optional/array-ref types, and `MCCFIInstruction`.

## Integration Points

Profile matching uses LTO name normalization. Binary and metadata rewriting use error helpers and CFI comparison. Symbol and YAML/profile code can use escaping helpers when names must be serialized or printed safely.

## Risks

String normalization heuristics must match actual compiler-generated suffix forms; overly broad matching can conflate unrelated functions. `clearList()` invalidates all references and iterators. Error helpers must be used consistently so fatal and recoverable errors are not confused.

## Test and Build Signals

Build signals include successful linkage of utility implementations. Behavioral signals include correct escaping round trips, expected LTO common-name extraction, proper error reporting, accurate DWARF target-register parsing, and correct equality behavior for CFI instructions.
