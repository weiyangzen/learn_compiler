# Research: sources/linux/tools/perf/util/sample.c

## Purpose
`sample.c` implements basic lifecycle and helper operations for `struct perf_sample`, especially lazy register dump allocation and instruction-byte fetching from a sample's thread address space.

## Important APIs/data structures
Public functions are `perf_sample__init`, `perf_sample__exit`, `perf_sample__user_regs`, `perf_sample__intr_regs`, and `perf_sample__fetch_insn`. Internal `elf_machine_max_instruction_length` maps ELF machine ids to conservative maximum instruction sizes.

## Control flow
Initialization either zeros the full sample or resets only fields that carry owned allocations or important defaults. Exit frees lazily allocated user/intr register dumps and a merged callchain copy when present. Register accessors allocate a `regs_dump` on first use and log allocation failure. Instruction fetching returns early when no IP is available or an instruction is already present, determines architecture from the thread, copies a conservative number of bytes via `thread__memcpy`, records the copied length, and refines x86 length using the x86 instruction decoder.

## Dependencies
The file depends on `sample.h`, `debug.h`, `thread.h`, ELF machine constants, `zalloc`, x86 instruction decoding, and machine/thread memory access helpers.

## Integration points
Parsed samples from evsel/evlist code use these helpers for lifecycle correctness. Report and analysis paths can call `perf_sample__fetch_insn` to populate `sample->insn` for disassembly or instruction-sensitive analysis.

## Risks
Partial initialization with `all=false` only resets selected fields, so callers must know the rest of the sample is valid or overwritten. Instruction length is conservative for non-x86 and can include extra bytes. Memory reads depend on current thread/machine mappings and may fail silently. Lazy allocation failures return `NULL` after logging.

## Test/build signals
Signals include lifecycle tests for register allocation/free, merged callchain freeing, instruction fetch across supported architectures, x86 decoder refinement, and failure handling when memory cannot be read.
