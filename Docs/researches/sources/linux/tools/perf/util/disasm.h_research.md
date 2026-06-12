# Research: sources/linux/tools/perf/util/disasm.h

## Purpose
This header defines the architecture and instruction parsing contracts used by perf annotation/disassembly code.

## Important APIs/data structures
- `struct e_machine_and_e_flags` is the architecture lookup key.
- `struct arch` describes an architecture's name, instruction table, objdump syntax characters, optional fused-instruction check, dynamic instruction association, and optional DWARF state update hook.
- `struct ins` binds a mnemonic to `struct ins_ops`.
- `struct ins_operands` stores parsed raw operands plus structured source, target, jump, or locked-instruction details.
- `struct ins_ops` defines operation-specific parse, free, print, and classification hooks.
- `struct annotate_args` carries state needed to convert a backend line into an annotation line.
- Public functions cover architecture lookup, instruction lookup/classification, line allocation/rendering, and symbol disassembly.

## Control flow
Consumers obtain a `struct arch` with `arch__find()`, use `disasm_line__new()` to parse each backend line, and render lines with `disasm_line__scnprintf()`. Architecture-specific code can call `arch__associate_ins_ops()` or implement `associate_instruction_ops` to lazily extend mnemonic handling. `symbol__disassemble()` acts as the higher-level batch entry that drives this line-level flow.

## Dependencies
The header depends on `map_symbol.h` and conditionally on DWARF support through `dwarf-aux.h`. It forward-declares most perf types to keep inclusion lighter, but users need the full definitions when dereferencing `map_symbol`, symbols, evsels, annotation options, or DWARF data.

## Integration points
Architecture backends plug in through `arch__new_*()` constructors and `struct arch` callbacks. Annotation code uses `annotate_args` and `disasm_line` allocation. Data type profiling can use the optional `update_insn_state` hook under libdw support. Instruction classification helpers are used by UI and annotation logic to identify calls, jumps, returns, locks, and fused instruction pairs.

## Risks
`struct ins_operands` uses a union for source/locked/jump state, so operation callbacks must agree on which variant they own and free. Instruction tables may be static or dynamically grown; callers must avoid mutating const storage except through the provided association helper. Architecture-specific objdump syntax characters are part of parsing correctness, so missing or wrong characters can silently misparse operands.

## Test/build signals
Compile coverage should include builds with and without `HAVE_LIBDW_SUPPORT`. Architecture tests should verify lookup by ELF machine and flags, suffix stripping, dynamic mnemonic association, operation-specific free paths, and correct classification by `ins__is_call()`, `ins__is_jump()`, `ins__is_ret()`, and `ins__is_lock()`.
