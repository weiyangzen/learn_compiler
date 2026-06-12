# Research: sources/linux/tools/perf/util/print_insn.c

## Purpose
`print_insn.c` formats sampled instruction bytes either as raw hex or disassembled assembly through the Capstone integration.

## Important APIs/Data Structures
- `sample__fprintf_insn_raw()` prints `sample->insn` bytes as two-digit hex separated by spaces.
- `fprintf_insn_asm()` wraps `capstone__fprintf_insn_asm()`.
- `sample__fprintf_insn_asm()` chooses 32/64-bit mode, attempts disassembly, and falls back to raw bytes.
- `struct perf_sample`, `struct thread`, `struct machine`, and `struct addr_location` provide sample and address context.

## Control Flow
The raw printer iterates `sample->insn_len`. The assembly path determines bitness from the mapped DSO when available, otherwise from normalized machine architecture names. It invokes Capstone with sample cpumode, instruction bytes, length, and IP. Negative disassembly results trigger raw hex fallback.

## Dependencies
- Capstone wrapper in `capstone.h`.
- Perf sample, symbol, machine, thread, map, and DSO helpers.
- `dump-insn.h` and debug-related headers for disassembly context.

## Integration Points
- Used by perf script/report paths that display sampled instruction bytes.
- Bridges sample data to the architecture-aware disassembler while preserving a raw fallback.

## Risks
- Bitness inference is heuristic when no DSO map is available.
- Disassembly support depends on Capstone availability and architecture support in the wrapper.
- Raw fallback preserves output but may hide disassembler failures unless debug logs are checked elsewhere.

## Test/Build Signals
- Build requires the Capstone wrapper object; actual external Capstone availability depends on perf configuration.
- Runtime tests should cover mapped 64-bit DSOs, unknown maps, failed disassembly fallback, and raw byte formatting.
