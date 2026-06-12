# Research: sources/linux/tools/perf/scripts/python/intel-pt-events.py

## Purpose
This perf script report decodes Intel PT-derived events into readable branch, instruction, source, power, event-trace, and PTWRITE output. It is intended for `perf script` sessions with Intel PT auxtrace data and can switch between branch-oriented output, instruction tracing, and source-line tracing.

## Important APIs and Data Structures
The main perf-script callbacks are `trace_begin`, `process_event`, `trace_end`, `auxtrace_error`, and `context_switch`. Global state tracks trace mode, optional `LibXED` disassembler, source-line de-duplication, per-CPU context switch strings, and interleaved output buffers. Helpers such as `print_ptwrite`, `print_cbr`, `print_evt`, and `print_common_ip` decode raw payloads and sample metadata.

## Control Flow
`trace_begin` parses script arguments, selects itrace options, attempts to load XED, and calls `perf_set_itrace_options`. For each sample, `process_event` dispatches to `do_process_event` directly or through `interleave_events`. `do_process_event` chooses output formatting based on event name prefixes and exact names, then prints IP, symbol, DSO, optional disassembly, source, or raw event payload. `trace_end` flushes interleaved output and prints a terminator.

## Dependencies
The script imports perf Python trace utilities through `PERF_EXEC_PATH`, uses `perf_sample_insn` and `perf_sample_srccode`, and optionally depends on local `libxed.py` plus system `libxed.so`. It also uses Python `struct`, `argparse`, `ctypes`, `io`, and `contextlib`.

## Integration Points
It integrates with perf's Python script ABI through generated callback names and `process_event(param_dict)`. `auxtrace_error` and `context_switch` are special callbacks emitted by perf's auxtrace scripting layer. `LibXED` is an optional integration point for decoding instruction bytes.

## Risks
Raw payload decoding assumes specific Intel PT event layouts. Disassembly assumes 64-bit mode in `disassem`. Missing `PERF_EXEC_PATH`, missing `libxed.so`, or unresolved symbols/source will degrade output. Interleaving stores strings in memory per CPU and can grow with large traces.

## Test and Build Signals
There is no standalone unit test in this file. Practical validation is `perf script -s intel-pt-events.py` on Intel PT data, with variants `--insn-trace`, `--src-trace`, and `--interleave`.
