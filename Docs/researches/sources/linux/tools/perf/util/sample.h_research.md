# Research: sources/linux/tools/perf/util/sample.h

## Purpose
`sample.h` defines `struct perf_sample`, the normalized in-memory representation of a variable-length perf sample event. It also declares helper structures for register dumps, stack dumps, grouped read values, AUX samples, SIMD flags, and instruction bytes.

## Important APIs/data structures
Important types are `struct regs_dump`, `struct stack_dump`, `struct sample_read_value`, `struct sample_read`, `struct aux_sample`, `struct simd_flags`, and `struct perf_sample`. Macros include `PERF_SAMPLE_REGS_CACHE_SIZE`, `sample_read_value_size`, `next_sample_read_value`, `sample_read_group__for_each`, `MAX_INSN`, and SIMD flag enums. Public functions include sample init/exit, lazy register accessors, and instruction fetch. `perf_sample__synth_ptr` computes an aligned pointer before raw data.

## Control flow
Perf sample parsing fills this structure from `union perf_event` data based on an evsel's sample type. Many pointer fields refer into the original event buffer, so the sample's lifetime is normally bounded by the event buffer lifetime. Owned allocations are limited to lazy register dump objects and special merged callchain copies, which must be released by `perf_sample__exit`.

## Dependencies
The header depends on Linux perf event types and forward declarations of `evsel`, `machine`, and `thread`. Consumers include parsing, reporting, auxtrace, scripting, Python, and raw dump paths.

## Integration points
This is one of perf's central data contracts. It is passed to scripting engines, auxtrace decoders, raw sample callbacks, Python event wrappers, and report logic.

## Risks
Pointer lifetime is the main risk: `raw_data`, `callchain`, branch data, stacks, reads, and AUX data can point into transient event storage. Register dumps are allocated lazily and must be freed. Sample field validity depends on sample type bits; consumers must not assume every field is populated.

## Test/build signals
Signals include sample parser tests for every `PERF_SAMPLE_*` bit, grouped read format handling with and without lost/id values, lazy register cache behavior, stack/raw/AUX pointer lifetime checks, and instruction fetch behavior.
