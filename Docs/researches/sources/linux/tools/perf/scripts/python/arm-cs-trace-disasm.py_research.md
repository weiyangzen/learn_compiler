# Research: sources/linux/tools/perf/scripts/python/arm-cs-trace-disasm.py

## Purpose

`arm-cs-trace-disasm.py` is a `perf script` Python handler that prints ARM CoreSight trace source lines and optional disassembly ranges.

## Important APIs/Data Structures

Important globals include `options`, `disasm_cache`, `cpu_data`, disassembly regexes, `sample_idx`, and source de-duplication globals. Helper functions include `default_objdump()`, `find_vmlinux()`, `get_dso_file_path()`, `read_disam()`, `print_disam()`, `print_srccode()`, and `process_event()`.

## Control Flow

Arguments are parsed at import time after `perf script --`. `process_event()` receives perf sample dictionaries, filters by time or sample index, maintains the prior branch address per CPU, validates DSO map ranges, optionally runs objdump over the derived address range, and prints source/symbol lines using `perf_sample_srccode()`.

## Dependencies

It imports `perf_sample_srccode` and `perf_config_get` from `perf_trace_context`, uses `objdump` or configured alternatives, reads `PERF_BUILDID_DIR`, and optionally locates `vmlinux`.

## Integration Points

The script is run via `perf script -s`. It consumes branch and instruction sample events produced from CoreSight decoding and uses perf's symbol/source-resolution context.

## Risks

Accurate disassembly depends on valid DSO paths, build IDs, map offsets, and vmlinux availability. `--kcore` improves decode accuracy but source lines are unavailable in that mode. The per-CPU previous-address algorithm assumes ordered branch samples.

## Test/Build Signals

Run with CoreSight perf data. Expected signals are the begin/end messages, source/symbol output, and disassembly when `-d` is supplied and DSOs are found.
