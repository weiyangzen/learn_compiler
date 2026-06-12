# Research: sources/linux/tools/lib/python/abi/helpers.py

## Purpose

`helpers.py` provides shared constants for the Python ABI tooling. It centralizes the ABI documentation root marker and debug-flag values used by the parser, regex converter, and system-symbol checker.

## Important APIs and Data Structures

`ABI_DIR` is the path marker `Documentation/ABI/`. `AbiDebug` is a simple class of integer bit flags: `WHAT_PARSING`, `WHAT_OPEN`, `DUMP_ABI_STRUCTS`, `UNDEFINED`, `REGEX`, `SUBGROUP_MAP`, `SUBGROUP_DICT`, `SUBGROUP_SIZE`, and `GRAPH`. `DEBUG_HELP` describes those flags for user-facing help.

## Control Flow

There is no executable control flow beyond class and constant definition at import time.

## Dependencies

The file has no imports and no external runtime dependencies.

## Integration Points

`abi_parser.py` uses `ABI_DIR` to normalize file references and `AbiDebug` to guard debug logging. `abi_regex.py` uses debug flags for regex conversion and subgroup diagnostics. `system_symbols.py` uses flags for undefined-symbol debugging and graph printing.

## Risks

The debug values are bit flags, so changing numbers can break callers that combine them. The help text must remain synchronized with the class values; it currently contains the user-visible descriptions.

## Test and Build Signals

Importing `abi.helpers` should expose all constants without side effects. CLI tests should verify debug flag parsing maps to the documented behavior and that `ABI_DIR` normalization still matches ABI paths.
