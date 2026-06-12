# Research: sources/linux/scripts/objdump-func

## Purpose
`objdump-func` disassembles selected functions from an object or binary and prints addresses relative to each function start.

## Important APIs/Data Structures
Usage is `objdump-func <file> <func> [<func> ...]`. It uses `${CROSS_COMPILE:-}objdump` and passes requested function names to a gawk script.

## Control Flow
The script validates arguments, runs `objdump -wdr`, toggles printing when a symbol label matches a requested function or compiler-added suffix, records the base address, and prefixes each printed instruction with relative offset.

## Dependencies
It depends on Bash, objdump, and `gawk -M`.

## Integration Points
It is a debugging/developer helper for inspecting generated code without manually searching full disassemblies.

## Risks
The script references `die` before defining it for the missing-gawk case, which can produce a shell error rather than a clean message. Symbol matching is regex-based.

## Test/Build Signals
Expected output contains only requested function ranges with four-digit relative offsets.
