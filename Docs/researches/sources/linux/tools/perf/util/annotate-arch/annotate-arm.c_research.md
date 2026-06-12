# Research: sources/linux/tools/perf/util/annotate-arch/annotate-arm.c

## Purpose

Creates ARM annotation architecture metadata and associates ARM branch/call mnemonics with perf instruction operations.

## Important APIs/Data Structures

Defines `struct arch_arm` embedding `struct arch` and regexes for call and jump instructions. Exports `arch__new_arm`; internal `arm__associate_instruction_ops` maps matched names to `call_ops` or `jump_ops`.

## Control Flow

Constructor allocates the arch, sets objdump comment and skip-function chars, compiles regexes for `bl/blx` with ARM conditions and `b/bx` jumps, and returns the arch. On regex failure it frees prior resources, sets `errno` to `SYMBOL_ANNOTATE_ERRNO__ARCH_INIT_REGEXP`, and returns null. Association lazily tests an instruction name and caches the selected ops in the arch.

## Dependencies

Depends on perf annotate/disasm ops, regex, zalloc, errno, and ARM condition-code syntax.

## Integration Points

Used by the annotation engine to parse ARM objdump output and understand call/jump semantics for navigation and annotation rendering.

## Risks

Regex coverage is intentionally concise and may miss newer or unusual ARM branch mnemonics. Regex resources are allocated but free path depends on broader arch teardown.

## Test/Build Signals

Annotate ARM binaries with conditional/unconditional branches, `bl`, `blx`, `b`, and `bx`; verify call/jump classification and constructor failure handling.
