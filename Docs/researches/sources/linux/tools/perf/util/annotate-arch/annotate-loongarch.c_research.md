# Research: sources/linux/tools/perf/util/annotate-arch/annotate-loongarch.c

## Purpose
This file adds LoongArch instruction parsing to perf annotate. Beyond classifying branch, call, and return mnemonics, it parses LoongArch call and jump targets from objdump operands so target names, symbols, offsets, and outside-function flags can be used by annotation output.

## Important APIs/data structures
`arch__new_loongarch()` creates the LoongArch `struct arch`. `loongarch__associate_ins_ops()` maps `bl` to custom call parsing, `jirl` to returns, and branch forms to custom jump parsing. `loongarch_call_ops` and `loongarch_jump_ops` are `struct ins_ops` instances using generic `call__scnprintf`/`jump__scnprintf` formatting with LoongArch-specific parse callbacks.

## Control flow
Call parsing searches the raw operand text for a `#` address and a `<symbol>` name, rejects names containing the architecture skip-functions marker, duplicates the name, translates objdump address to memory address, and resolves the target with `maps__find_ams()`. Jump parsing extracts comment and function-start markers, chooses either the `#` address or raw address, translates it through the current map, determines whether it falls outside the current symbol, resolves a symbol when possible, and stores a local offset when the target stays inside the function.

## Dependencies
The file depends on the perf map, maps, symbol, and thread layers for address conversion and target resolution. It uses `map__objdump_2mem()`, `map__rip_2objdump()`, `map__map_ip()`, `maps__find_ams()`, `thread__maps()`, `addr_map_symbol__exit()`, and `map__get()`. Allocation uses `zalloc()` and `strdup()`.

## Integration points
The parsed target data populates `ins_operands.target`, which the generic annotation layer uses for call printing, local jump validation, jump arrows, and basic-block traversal. `arch->objdump.comment_char = '#'` informs shared operand parsing where objdump comments start.

## Risks
The parsers assume objdump emits `#<hex> <name>`-style target text and angle-bracketed symbols; malformed or style-changed output can return `-1`. `loongarch_jump__parse()` compares `c > ops->jump.raw_func_start` without first ensuring `c` is non-NULL, relying on pointer comparison behavior that is fragile. Memory ownership of duplicated target names depends on generic `jump__delete` for jumps and shared call cleanup conventions.

## Test/build signals
Build signals are successful perf compilation with LoongArch support. Runtime tests should annotate LoongArch code with `bl`, `jirl`, unconditional `b`, and conditional `beq/bne/blt/bge/bltu/bgeu` forms, checking symbol resolution for in-function and out-of-function targets plus malformed operands.
