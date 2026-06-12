# Research: sources/linux/include/trace/stages/stage5_get_offsets.h

## Purpose
Implements stage 5 size calculation and offset assignment for dynamic trace-event payloads. This file is included by the central trace-event headers with different macro definitions, so it participates in turning declarative event descriptions into C structures, metadata, callbacks, and print functions.

## Important APIs/Data Structures
Important macros are `__entry`, `__STAGE5_STRING_SRC_H`, `__field(type, item)`, `__field_ext(type, item, filter_type)`, `__field_struct(type, item)`, `__field_struct_ext(type, item, filter_type)`, `__array(type, item, len)`, `__dynamic_array(type, item, len)`, `__string(item, src)`, `__string_len(item, src, len)`, `__vstring(item, fmt, ap)`, `__rel_dynamic_array(type, item, len)`, `__rel_string(item, src)`, `__rel_string_len(item, src, len)`, `__bitmask_size_in_bytes_raw(nr_bits)`, `__bitmask_size_in_longs(nr_bits)`, `__bitmask_size_in_bytes(nr_bits)`, `__bitmask(item, nr_bits)`, `__cpumask(item)`, `__rel_bitmask(item, nr_bits)`, plus 3 more. Referenced structures include `_test_no_array_`, and detected trace field categories include `int`, `type`, `item`, `char`, `unsigned long`, `field`, `u8`. The macros in this stage intentionally redefine common trace-event tokens such as `__field`, `__array`, `__dynamic_array`, `__string`, `__bitmask`, `__cpumask`, `__sockaddr`, and their relative-data variants according to the stage purpose.

Substantive local helper macros/constants:
- `__entry` = `entry`
- `__STAGE5_STRING_SRC_H` = `(empty replacement)`
- `__field(type, item)` = `\`
- `__field_ext(type, item, filter_type)` = `\`
- `__field_struct(type, item)` = `\`
- `__field_struct_ext(type, item, filter_type)` = `\`
- `__array(type, item, len)` = `(empty replacement)`
- `__dynamic_array(type, item, len)` = `\`
- `__string(item, src)` = `__dynamic_array(char, item, \`
- `__string_len(item, src, len)` = `__dynamic_array(char, item, (len) + 1)\`
- `__vstring(item, fmt, ap)` = `__dynamic_array(char, item, \`
- `__rel_dynamic_array(type, item, len)` = `\`
- `__rel_string(item, src)` = `__rel_dynamic_array(char, item, \`
- `__rel_string_len(item, src, len)` = `__rel_dynamic_array(char, item, (len) + 1)\`
- `__bitmask_size_in_bytes_raw(nr_bits)` = `\`
- `__bitmask_size_in_longs(nr_bits)` = `\`
- ... 7 additional macro definitions in the same header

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
