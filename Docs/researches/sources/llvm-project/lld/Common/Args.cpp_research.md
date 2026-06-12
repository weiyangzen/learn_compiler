# Research: sources/llvm-project/lld/Common/Args.cpp

## Purpose
This file provides small shared command-line argument helpers used by lld drivers. It centralizes integer parsing, option-list extraction, response-style line filtering, `-z key=value` handling, LTO codegen optimization clamping, and executable-name normalization.

## Important APIs/Data Structures
`lld::args::getCGOptLevel` clamps LTO codegen optimization levels to the range expected by LLVM codegen. `getInteger` and `getHex` parse last-option values using decimal or hexadecimal bases. `getStrings` returns all values for a repeated option ID. `getZOptionValue` scans `-z`-style key/value arguments, claims matched arguments, and reports invalid integers. `getLines` trims nonempty, non-comment lines from a memory buffer. `getFilenameWithoutExe` strips a case-insensitive `.exe` suffix before returning the stem.

## Control Flow
Each helper is called by a driver after LLVM option parsing has produced an `InputArgList`. Numeric helpers fetch the last matching argument and report through lld's global error handler on parse failure. `getZOptionValue` iterates all matching options and lets later values overwrite the current value.

## Dependencies
The file depends on `lld/Common/Args.h`, lld diagnostics, LLVM option lists, string parsing, string refs, small vectors, and path utilities.

## Integration Points
Driver implementations for ELF, COFF, Mach-O, and WebAssembly can use these helpers to avoid duplicating option parsing behavior. Error reporting integrates with `ErrorHandler.cpp`.

## Risks
Invalid numeric input returns zero after reporting an error, so callers must respect the global error state. `getZOptionValue` mutates option claim state, which can affect unused-argument diagnostics. `getLines` treats only `#` at the first trimmed character as a comment.

## Test/Build Signals
Tests should cover decimal and hex parsing, bad numeric diagnostics, repeated options, `-z key=value` claiming, response-file line filtering, and `.exe` suffix handling on case-insensitive names. Build signals are mostly API compatibility with LLVM option classes.
