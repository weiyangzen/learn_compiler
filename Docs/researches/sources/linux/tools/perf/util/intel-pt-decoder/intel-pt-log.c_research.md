# Research: sources/linux/tools/perf/util/intel-pt-decoder/intel-pt-log.c

## Purpose
`intel-pt-log.c` implements optional debug logging for Intel PT decoding. It supports direct file/stdout logging and a bounded in-memory log buffer that can be dumped on error.

## Important APIs/Data Structures
Global state includes the output `FILE *`, log file name, `intel_pt_enable_logging`, error-dump settings, and a `struct log_buf`. `struct log_buf` stores a circular character buffer, head offset, wrap flag, and backend file. Public functions enable/disable logging, set the log name, dump the buffer, log packets, log decoded instructions, log instructions without bytes, and log formatted text.

## Control Flow
`intel_pt_log_enable()` records settings and turns on the global flag. `intel_pt_log_open()` lazily opens either `<name>.log` or stdout and wraps it with `fopencookie()` when dump-on-error buffering is requested. Packet and instruction logging format raw bytes plus descriptions from packet/instruction helpers. The circular buffer writer advances the head and marks wrapping; dump output skips a partial first line after wrap.

## Dependencies
The file depends on stdio, stdarg, string/memory allocation, Linux zalloc/kernel helpers, `intel-pt-log.h`, `intel-pt-insn-decoder.h`, and `intel-pt-pkt-decoder.h`. `fopencookie()` requires GNU libc-style cookie I/O support.

## Integration Points
Intel PT decoder internals call these functions through guarded macros in `intel-pt-log.h`. Packet descriptions come from `intel_pt_pkt_desc()`, and instruction descriptions come from `intel_pt_insn_desc()`.

## Risks
Logging state is process-global and not synchronized, so parallel decoder use can interleave output. `intel_pt_log_set_name()` uses bounded copy but then appends `.log`, relying on reserved space. Allocation failure disables buffering or logging paths depending on where it occurs. Cookie I/O portability can matter outside glibc-like environments.

## Test/Build Signals
Build signals include availability of GNU cookie I/O and packet/instruction decoder symbols. Runtime tests should cover stdout logging, named-file logging, enable/disable behavior, ring-buffer wrap and dump behavior, packet description logging, and instruction logging for valid and bad descriptions.
