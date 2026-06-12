# Research: sources/linux/tools/perf/util/intel-pt-decoder/intel-pt-log.h

## Purpose
This header declares optional Intel PT decoder logging and provides cheap logging macros that compile call sites to guarded function calls.

## Important APIs/Data Structures
Public functions include `intel_pt_log_fp()`, `intel_pt_log_enable()`, `intel_pt_log_disable()`, `intel_pt_log_set_name()`, `intel_pt_log_dump_buf()`, packet logging, instruction logging with or without bytes, and formatted logging. Macros `intel_pt_log`, `intel_pt_log_packet`, `intel_pt_log_insn`, and `intel_pt_log_insn_no_data` check global `intel_pt_enable_logging` before calling implementation functions. `x64_fmt` centralizes 64-bit hex formatting.

## Control Flow
Call sites invoke macros; if logging is disabled, no helper is called. When enabled, the backing implementation lazily opens a file or stdout and writes formatted packet, instruction, or generic text.

## Dependencies
The header depends on Linux compiler annotations, standard integer formatting headers, and forward declarations for Intel PT packet and instruction types.

## Integration Points
The Intel PT decoder and packet/instruction debug paths use this logging layer. It can write to a named `.log` file, stdout, or an error-dump buffer configured by the implementation.

## Risks
Logging is controlled by global state, so concurrent decoders can share output and configuration. Format macros require callers to pass correct integer types. Logging should remain side-effect-light because call sites often sit in tight decode loops.

## Test/Build Signals
Build checks should cover logging-disabled and logging-enabled call sites. Runtime tests can enable logging, set a name, log packets/instructions/text, disable logging, and verify no output occurs after disable.
