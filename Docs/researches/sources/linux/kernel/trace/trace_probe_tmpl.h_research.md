# Research: sources/linux/kernel/trace/trace_probe_tmpl.h

## Purpose
`trace_probe_tmpl.h` is a header template for executing parsed probe fetch instructions. Concrete probe implementations provide the top-level `process_fetch_insn()` and include this template to get common bottom-half logic for stores, dereferences, strings, bitfields, arrays, dynamic-data sizing, and argument storage.

## Important APIs/Data Structures
- `fetch_store_raw()` stores scalar values at 1, 2, 4, 8, or native word size.
- `fetch_apply_bitfield()` applies left/right shifts for extracted bitfields.
- `process_common_fetch_insn()` handles common source ops such as immediate values, current command name, and allocated data.
- `process_fetch_insn_bottom()` performs dereference, store, optional bitfield modification, optional array iteration, and final `FETCH_OP_END` validation.
- `__get_data_size()` sums dynamic string sizes for a trace probe before record allocation.
- `store_trace_args()` writes all parsed probe arguments into the fixed and dynamic regions of a trace record.

## Control Flow
- Fetch execution is staged: source op from the caller, dereference loop, store operation, optional bitfield modifier, optional array loop, then end-marker validation.
- For dynamic strings, the same instruction path supports a sizing pass with `dest == NULL` and a storing pass with initialized `__data_loc` metadata.
- Array loops either advance fixed-size memory/scalar destinations or update successive string `__data_loc` entries for arrays of strings.

## Dependencies
- Requires definitions from `trace_probe.h` and memory/string helpers such as `fetch_store_string()`, `probe_mem_read()`, and user variants, usually from `trace_probe_kernel.h`.
- Calls symbol formatting through `sprint_symbol()` for `symstr` fetches.
- Depends on concrete includers to implement first-stage probe-specific sources like registers, stack, arguments, tracepoint arguments, or return values.

## Integration Points
- Included by probe event backends to ensure a consistent fetch virtual machine across kprobes, eprobes, and related dynamic tracing mechanisms.
- The output records it fills are later formatted by `trace_probe_print_args()` and trace-event format machinery.

## Risks
- The stage machine assumes valid instruction ordering from the parser; malformed instruction arrays return `-EILSEQ` but can still expose subtle bugs if new ops are added inconsistently.
- Dynamic data size and copy passes can disagree if probed memory changes.
- Pointer arithmetic over `void *` and data-location offsets must remain compiler/kernel-compatible.
- Array-of-string handling is more complex than fixed arrays and is sensitive to consumed-length updates.

## Test/Build Signals
- Dynamic probes fetching scalars, strings, user strings, symbol strings, bitfields, and arrays exercise this template.
- Build coverage must include all concrete includers because missing first-stage `process_fetch_insn()` support appears only per backend.
