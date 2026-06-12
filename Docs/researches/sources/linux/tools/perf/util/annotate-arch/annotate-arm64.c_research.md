# Research: sources/linux/tools/perf/util/annotate-arch/annotate-arm64.c

## Purpose

Creates ARM64 annotation architecture metadata, classifies control-flow instructions, and parses ARM64 move-style operands for annotation display.

## Important APIs/Data Structures

Defines `struct arch_arm64` with call/jump regexes. Exports `arch__new_arm64`. Defines `arm64_mov_ops` with `arm64_mov__parse` and `mov__scnprintf`; associates jumps, calls, returns, or move ops in `arm64__associate_instruction_ops`.

## Control Flow

Constructor allocates arch state, sets name/id/comment/skip chars, compiles regexes for `bl/blr` calls and broad ARM64 branch forms, and returns the arch or fails with `SYMBOL_ANNOTATE_ERRNO__ARCH_INIT_REGEXP`. Instruction association checks jump, call, `ret`, and defaults to mov ops. Mov parsing splits raw operands around a comma, duplicates source/target strings, parses a hex target address, extracts a `<symbol>` name, and cleans up on failure.

## Dependencies

Depends on perf annotate/disasm operations, regex, zalloc, errno, string parsing, and Linux compiler annotations.

## Integration Points

Used by annotation/disassembly code for ARM64 symbols to enable call/jump/return navigation and operand formatting.

## Risks

Defaulting unmatched instructions to mov ops can attempt parsing on non-move mnemonics. Operand parsing assumes objdump-like `addr <name>` syntax and mutates the raw operand string temporarily. Regex coverage should be checked as ARM64 branch syntax evolves.

## Test/Build Signals

Annotate ARM64 binaries with `bl`, `blr`, `b.*`, `br`, `cbz/cbnz`, `tbz/tbnz`, `ret`, and operand forms containing symbols. Include parse-failure cases for malformed operands.
