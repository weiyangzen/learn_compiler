# Research: sources/linux/kernel/trace/trace_printk.c

## Purpose

This file implements `trace_printk()` and related trace-buffer print helpers. It supports binary printk records, string-only records, per-instance trace array printing, format-string discovery through tracefs, module format preservation, and per-CPU scratch buffers for lockless formatting.

## Important APIs and Data Structures

- With modules enabled, `trace_bprintk_fmt_list`, `btrace_mutex`, and `struct trace_bprintk_fmt` preserve module format strings after module load.
- `trace_printk_enabled` globally gates trace printk recording through `trace_printk_control()`.
- Exported entry points include `__trace_bprintk()`, `__ftrace_vbprintk()`, `__trace_printk()`, `__ftrace_vprintk()`, `__trace_array_puts()`, `__trace_puts()`, `__trace_bputs()`, `trace_printk_init_buffers()`, `trace_array_printk()`, `trace_array_init_printk()`, and `trace_vprintk()`.
- `struct trace_buffer_struct` and per-CPU `trace_percpu_buffer` provide four nesting levels of temporary formatting buffers.
- `show_format_seq_ops` and `ftrace_formats_fops` expose `printk_formats` for mapping binary format addresses to text.
- `printk_binsafe()` forces non-binary printing for boot-mapped trace buffers.

## Control Flow

Early init registers a module notifier, and fs init creates the `printk_formats` tracefs file. Module load notifications copy module trace printk format strings into a persistent list. Print calls first check global enable state, trace flags, selftest/tracing-disabled state, and binary safety. Binary paths use `vbin_printf()` into a per-CPU scratch buffer and reserve `TRACE_BPRINT` or `TRACE_BPUTS` events; text paths use `vscnprintf()` or direct string copies into `TRACE_PRINT` records. Successful commits optionally capture a stack trace. `trace_printk_init_buffers()` allocates per-CPU scratch buffers, emits the prominent debug-use warning, expands tracing buffers, and starts command-line recording when needed. The `printk_formats` seq_file walks core trace printk formats, tracepoint strings, and saved module formats.

## Dependencies

The file depends on trace core ring-buffer APIs, trace array flags, tracefs creation, module notifier infrastructure, security lockdown for tracefs reads, per-CPU allocation, seq_file, user access, list/mutex/slab utilities, and linker-provided sections such as `__trace_bprintk_fmt` and `__tracepoint_str`.

## Integration Points

Kernel trace printk macros call the exported low-level functions here. Trace output formatting in `trace_output.c` decodes `TRACE_PRINT`, `TRACE_BPRINT`, and `TRACE_BPUTS` records. The `printk_formats` tracefs file lets user-space tooling decode binary printk format pointers. Module integration ensures format strings remain valid after module text/data lifetimes would otherwise be problematic.

## Risks

- `trace_printk()` is intentionally debug-only and allocates extra memory; accidental production use is explicitly warned.
- Binary printk records are unsafe for boot-mapped buffers, so `printk_binsafe()` fallback must be preserved.
- Per-CPU scratch buffer nesting is limited to four; deeper recursion drops output.
- Format-string lifetime for modules depends on notifier copying and list locking.
- The scoped source contains a duplicated `if (str == *ptr)` in `trace_is_tracepoint_string()`, which changes local source quality and may be a compile or readability issue depending on exact parsing context.

## Test and Build Signals

Build coverage should include modules enabled/disabled, lockdown-enabled tracefs reads, and per-instance trace array printing. Runtime signals include the debug warning on first buffer allocation, records appearing for `trace_printk`, `trace_puts`, and binary variants, readable `printk_formats`, module format preservation across module load, stack capture when configured, and correct no-output behavior when tracing or printk tracing is disabled.
