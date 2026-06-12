# Research: sources/linux/tools/objtool/disas.c

## Purpose

`disas.c` provides objtool's disassembly and diagnostic rendering support. It wraps libopcodes/BFD disassembly, formats instruction addresses and symbols, prints validation traces, and presents alternatives side-by-side or compactly.

## Important APIs and Data Structures

- `struct disas_context` stores the objtool file, current instruction, BFD disassemble info, result buffer, and disassembler function.
- `struct disas_alt` stores rendered default and alternative instruction streams.
- Public APIs include `disas_context_create()`, `disas_context_destroy()`, `disas_result()`, `disas_print_info()`, `disas_print_insn()`, `disas_insn()`, `disas_alt_type_name()`, `disas_alt_name()`, `disas_warned_funcs()`, and `disas_funcs()`.
- `disas_info_init()` is the generic helper called by architecture-specific `arch_disas_info_init()` implementations.

## Control Flow

`disas_context_create()` initializes BFD disassembly callbacks over already-loaded objtool section data, asks the architecture hook to set BFD arch/machine/options, sets endian mode from the ELF header, and obtains the disassembler function. Single-instruction disassembly sets the current section buffer and calls the BFD disassembler into a bounded result string.

Alternative rendering builds a default column plus one column per alternative, names alternatives by type and CPU feature flags, disassembles each stream, trims trailing NOPs, and prints either wide or compact output based on `opts.wide`. Function disassembly iterates function instructions, replacing alternative sites with rendered alternative groups.

## Dependencies

The file depends on BFD/libopcodes, objtool architecture hooks, check data structures, special alternative structures, warning helpers, `buffer_read_memory`, and global output options.

## Integration Points

`check.c` creates a disassembly context for verbose warnings, backtraces, tracing, or explicit `--disas`. Architecture files supply BFD setup. Special-section and alternative data built by `check.c` drive alternative visualization. Warning paths use `objtool_disas_insn()` to include current instruction text.

## Risks

The single-instruction result buffer is fixed at 1024 bytes and reports truncation. Alternative rendering has hard limits of five alternatives and fifty instructions per alternative. Address printing must account for alternatives being disassembled at original-code addresses; otherwise branch targets inside alternatives are confusing. BFD initialization failures disable some diagnostics.

## Test and Build Signals

Signals include successful builds with `DISAS`/BFD support, correct architecture and endian selection, readable `--disas` output for whole functions or patterns, useful verbose warning disassembly, and coherent compact/wide output for alternatives, exception-table entries, and jump-label alternatives.
