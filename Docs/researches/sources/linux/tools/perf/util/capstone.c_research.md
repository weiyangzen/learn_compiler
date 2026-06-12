# Research: sources/linux/tools/perf/util/capstone.c

## Purpose
Integrates libcapstone disassembly into perf annotation and instruction printing, including optional runtime `dlopen` support.

## Important APIs/data structures
Exports `capstone__fprintf_insn_asm`, `symbol__disassemble_capstone`, and `symbol__disassemble_capstone_powerpc`. Internal wrappers abstract `cs_open`, `cs_option`, `cs_disasm`, `cs_free`, and `cs_close`. `struct find_file_offset_data` tracks ELF segment offset lookup for PowerPC.

## Control flow
`capstone_init` maps perf machine names to Capstone architecture/mode and enables x86 details. Single-instruction printing disassembles one instruction and resolves x86 immediate operands to symbols. Full symbol disassembly reads bytes from DSOs, creates annotation lines, disassembles sequentially, and falls back to objdump by clearing generated lines if decoding is incomplete.

## Dependencies
Depends on Capstone headers/library, optional `dlopen`, perf annotate/disasm/symbol/map/thread/machine/namespaces helpers, ELF map reading, and namespace entry for target files.

## Integration points
Used by perf annotate and instruction formatting paths when libcapstone support is enabled and no explicit objdump path is requested.

## Risks
Architecture coverage is partial. `print_capstone_detail` has an early duplicated `return`, so detail annotation is effectively disabled after the x86 check. Incomplete disassembly discards generated lines. Runtime `dlopen` failures must degrade cleanly.

## Test/build signals
Build depends on `HAVE_LIBCAPSTONE_SUPPORT` and possibly `LIBCAPSTONE_DLOPEN`. Tests should cover x86 symbol operands, missing capstone, fallback to objdump, namespace file access, and PowerPC raw instruction line generation.
