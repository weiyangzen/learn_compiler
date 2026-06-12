# Research: sources/linux/kernel/trace/trace_output.c

## Purpose

This file is the core trace event output formatter and event-type registry for ftrace. It provides helper functions used by trace events, maintains the mapping from event type IDs to `struct trace_event`, formats common built-in event records, and registers the built-in trace event printers during initialization.

## Important APIs and Data Structures

- `trace_event_sem` and `event_hash` protect and store registered `struct trace_event` instances by type.
- Exported formatting helpers include `trace_print_flags_seq()`, `trace_print_symbols_seq()`, u64 variants, `trace_print_bitmask_seq()`, `trace_print_hex_seq()`, `trace_print_array_seq()`, `trace_print_hex_dump_seq()`, `trace_raw_output_prep()`, `trace_event_printf()`, and `trace_output_call()`.
- Symbol/context helpers include `trace_seq_print_sym()`, `seq_print_ip_sym()`, `trace_print_lat_fmt()`, `trace_print_context()`, `trace_print_lat_context()`, and optional `print_function_args()`.
- Event registry APIs include `ftrace_find_event()`, `trace_event_read_lock()`, `trace_event_read_unlock()`, `register_trace_event()`, `__unregister_trace_event()`, and `unregister_trace_event()`.
- Field printing is handled by `print_event_fields()`, `print_fields()`, and `print_array()`.
- Built-in event printers cover function calls, context switches, wakes, stacks, user stacks, hwlat, osnoise, timerlat, bputs, bprint, printk, raw data, and repeated functions.
- `events[]` lists built-in trace events registered by `init_events()`.

## Control Flow

Formatting helpers append text or binary fields to `trace_seq` buffers and return either a buffer pointer or a trace return status. Event print callbacks receive a `trace_iterator`, cast `iter->ent` to the expected record type, write human/raw/hex/binary output, and call `trace_handle_return()`. Registry operations allocate a dynamic type if needed, reject duplicate types, insert into `event_hash` under `trace_event_sem`, and remove/free type IDs on unregister. `init_events()` walks the built-in `events[]` array and registers each event type.

## Dependencies

This file depends on trace core data structures from `trace.h`, trace sequence APIs, kallsyms, ftrace, kprobes, scheduler/MM helpers, BTF/BPF for function argument decoding, IDA allocation, hashtables, and `trace_btf.h`. Several output paths depend on trace flags such as `SYM_OFFSET`, `SYM_ADDR`, `IRQ_INFO`, `VERBOSE`, `RECORD_TGID`, `BITMASK_LIST`, and time-unit iterator flags.

## Integration Points

All trace producers that use built-in `TRACE_*` record types rely on these printers when users read trace buffers. Dynamic trace events use the registry APIs to add/remove their event output handlers. `trace_output.h` exposes these helpers to other tracing files, including kdb, mmiotrace, kprobes, and generic trace event code. `TRACE_OSNOISE` and `TRACE_TIMERLAT` records emitted by `trace_osnoise.c` are formatted here.

## Risks

- Event type registration must be synchronized; duplicate or missing types lead to unknown or misformatted trace entries.
- Output functions must match the exact binary layout of trace entries. Mismatches corrupt user-visible output or field dumps.
- Symbol printing can touch task/mm state for user stacks; locking and null handling are important.
- `print_function_args()` depends on BTF availability and architecture argument capture limits, so it must degrade gracefully.
- The scoped source contains an extra closing brace after `trace_ctxwake_bin()` in this local tree, which is a compile-time risk.

## Test and Build Signals

Build signals include successful compilation with and without BTF/function-argument support. Runtime signals include successful `init_events()` registration, correct trace output in normal/raw/hex/binary modes, readable event field metadata, correct symbol formatting options, osnoise/timerlat output formatting, and no warnings from duplicate event registration.
