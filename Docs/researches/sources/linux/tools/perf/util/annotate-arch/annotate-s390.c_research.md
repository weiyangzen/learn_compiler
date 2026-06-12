# Research: sources/linux/tools/perf/util/annotate-arch/annotate-s390.c

## Purpose
This file implements s390-specific perf annotate support. It classifies jump, call, return, and PC-relative load/store instructions, parses call and move operands, and extracts basic CPU family information from s390 cpuid strings.

## Important APIs/data structures
`arch__new_s390()` initializes the architecture object and optionally parses cpuid. `s390__associate_ins_ops()` chooses `jump_ops`, `ret_ops`, `s390_call_ops`, or `s390_mov_ops`. `s390_call__parse()` fills call target address, name, and symbol. `s390_mov__parse()` splits source and target operands for PC-relative load/store instructions.

## Control flow
Instruction association first treats mnemonics containing `j`, `bct`, or `br` as jumps, then overrides `bras`, `brasl`, and `basr` as calls, `br` as return, and specific relative load/store mnemonics as move operations. Call parsing extracts the address after a comma, reads an angle-bracketed symbol name, duplicates it, maps objdump to memory address, and resolves a target symbol. Move parsing splits raw operands at the comma, records source/target raw strings, parses the target address, and stores the target symbol name from `<...>`.

## Dependencies
The file depends on perf map/symbol/thread helpers for address translation and symbol lookup, `annotate.h` and `annotate-data.h` for operation and type-profile integration, and `debug.h` for error codes. It uses `zfree()`, `strtoull()`, `sscanf()`, and standard string helpers.

## Integration points
The parsed call and move data feeds shared disassembly rendering, symbol resolution, and typed-data operand extraction. `arch->family` populated by cpuid parsing is available to generic architecture logic, though only family/model zeroing is done here.

## Risks
Jump classification uses `strchr(name, 'j')`, which is broad and can classify any mnemonic containing `j` as a jump. Call and move parsers assume specific objdump text with commas and angle-bracketed names. `arch__new_s390()` leaks the allocated arch on cpuid parse failure because it returns NULL without freeing. The cpuid parser accepts only strings with at least family/model-capacity fields.

## Test/build signals
Build should cover both cpuid and no-cpuid constructor paths. Runtime tests should include `bras`, `brasl`, `basr`, `br`, relative load/store forms, ordinary branch forms, malformed operand strings, and cpuid strings with and without optional CPU measurement fields.
