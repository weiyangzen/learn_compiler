# Research: sources/linux/include/trace/stages/stage3_trace_output.h

## Purpose
Implements stage 3 print-time accessors and formatting helpers used by TP_printk expressions. This file is included by the central trace-event headers with different macro definitions, so it participates in turning declarative event descriptions into C structures, metadata, callbacks, and print functions.

## Important APIs/Data Structures
Important macros are `__entry`, `TP_printk(fmt, args...)`, `__get_dynamic_array(field)`, `__get_dynamic_array_len(field)`, `__get_str(field)`, `__get_rel_dynamic_array(field)`, `__get_rel_dynamic_array_len(field)`, `__get_rel_str(field)`, `__get_bitmask(field)`, `__get_cpumask(field)`, `__get_rel_bitmask(field)`, `__get_rel_cpumask(field)`, `__get_sockaddr(field)`, `__get_rel_sockaddr(field)`, `__print_flags(flag, delim, flag_array...)`, `__print_symbolic(value, symbol_array...)`, `__print_flags_u64(flag, delim, flag_array...)`, `__print_symbolic_u64(value, symbol_array...)`, `__print_flags_u64(flag, delim, flag_array...)`, `__print_symbolic_u64(value, symbol_array...)`, plus 11 more. Referenced structures include `sockaddr`, `trace_print_flags`, `trace_print_flags_u64`, and detected trace field categories include none. The macros in this stage intentionally redefine common trace-event tokens such as `__field`, `__array`, `__dynamic_array`, `__string`, `__bitmask`, `__cpumask`, `__sockaddr`, and their relative-data variants according to the stage purpose.

Substantive local helper macros/constants:
- `__entry` = `field`
- `TP_printk(fmt, args...)` = `fmt "\n", args`
- `__get_dynamic_array(field)` = `\`
- `__get_dynamic_array_len(field)` = `\`
- `__get_str(field)` = `((char *)__get_dynamic_array(field))`
- `__get_rel_dynamic_array(field)` = `\`
- `__get_rel_dynamic_array_len(field)` = `\`
- `__get_rel_str(field)` = `((char *)__get_rel_dynamic_array(field))`
- `__get_bitmask(field)` = `\`
- `__get_cpumask(field)` = `__get_bitmask(field)`
- `__get_rel_bitmask(field)` = `\`
- `__get_rel_cpumask(field)` = `__get_rel_bitmask(field)`
- `__get_sockaddr(field)` = `((struct sockaddr *)__get_dynamic_array(field))`
- `__get_rel_sockaddr(field)` = `((struct sockaddr *)__get_rel_dynamic_array(field))`
- `__print_flags(flag, delim, flag_array...)` = `\`
- `__print_symbolic(value, symbol_array...)` = `\`
- ... 15 additional macro definitions in the same header

## Control Flow
The control flow is preprocessor-driven rather than runtime-driven. A trace event header is included multiple times; each pass loads a stage file that assigns a different meaning to the same declarative macros. This stage contributes its portion of the generated event machinery and then yields to the next stage in `trace_events.h` or `trace_custom_events.h`.

## Dependencies
Direct includes are none. The file depends on the surrounding trace-event include discipline, compiler support for attributes/sections used by trace definitions, and type names supplied by the event headers being expanded.

## Integration Points
The integration point is the generic trace infrastructure in `include/trace/trace_events.h`, `include/trace/trace_custom_events.h`, and `include/trace/perf.h`. Any trace event that uses standard `TP_STRUCT__entry`, `TP_fast_assign`, and `TP_printk` syntax indirectly relies on this stage.

## Risks
Small macro changes can affect every tracepoint in the kernel. Alignment, offset, relative-data, and string-size calculations are especially sensitive because they define raw ring-buffer layout and tracefs format metadata. A compiler or translator should preserve macro names and expansion order instead of treating this as ordinary single-pass C.

## Test/Build Signals
Strong signals are an allmodconfig or trace-heavy kernel build, successful generation of tracefs `format` files for varied events, and runtime tracing of events that exercise fixed fields, dynamic arrays, strings, bitmasks, cpumasks, and sockaddr fields.
