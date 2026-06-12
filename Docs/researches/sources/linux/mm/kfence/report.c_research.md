# Research: sources/linux/mm/kfence/report.c

## Purpose
`report.c` formats and handles KFENCE memory safety reports. It parses `kfence.fault=`, prints stack traces and object metadata, formats canary corruption details, taints the kernel, emits error-report trace events, and converts report outcomes into report/oops/panic behavior.

## Important APIs and Data Structures
- Boot parameter: `kfence.fault=report|oops|panic`.
- Output helper: `seq_con_printf()` prints to either `seq_file` or console.
- Stack helpers: `get_stack_skipnr()`, `kfence_print_stack()`, and `kfence_to_kp_stack()`.
- Object/report APIs: `kfence_print_object()`, `kfence_report_error()`, `kfence_handle_fault()`, and `__kfence_obj_info()`.
- Error inputs: `enum kfence_error_type`, `enum kfence_fault`, `struct kfence_metadata`, and `struct kfence_track`.

## Control Flow
`kfence_report_error()` captures a stack from `pt_regs` or the current stack, validates metadata requirements, disables lockdep for printk safety, prints the report delimiter and type-specific header, dumps the stack, prints locked object metadata when available, emits register or dump-stack footer details, calls `trace_error_report_end()`, reenables lockdep, checks `panic_on_warn`, taints the kernel, and returns the configured KFENCE fault action.

Callers pass the returned action to `kfence_handle_fault()`, which ignores report-only faults, calls `BUG()` for oops mode, or disables KFENCE and panics for panic mode. `kfence_print_object()` formats debugfs/report object state and allocation/free stacks. Under `CONFIG_PRINTK`, `__kfence_obj_info()` fills generic slab object info structures for printk object diagnostics.

## Dependencies
The file depends on printk, stacktrace APIs, scheduler debug/register printing, lockdep, panic handling, trace events, `no_hash_pointers`, architecture function-name prefixes from `<asm/kfence.h>`, KFENCE metadata definitions, and slab object-info structures under `CONFIG_PRINTK`.

## Integration Points
- `core.c` calls `kfence_report_error()` for out-of-bounds, use-after-free, corruption, invalid access, and invalid free.
- Debugfs object listing calls `kfence_print_object()`.
- Kernel object diagnostics can call `__kfence_obj_info()` for KFENCE-backed slab objects.
- The generic error-report tracepoint receives `ERROR_DETECTOR_KFENCE`.

## Risks
- Stack skipping relies on symbol-name prefixes; compiler tail calls, architecture prefixes, or allocator renaming can expose allocator internals or hide the true caller.
- Report code may run in printk-unfriendly contexts; it intentionally disables lockdep but still risks printk recursion or deadlock in extreme cases.
- Canary byte printing hides contents unless `no_hash_pointers` is set; tests and diagnostics must account for both modes.
- `kfence_handle_fault(KFENCE_FAULT_PANIC)` disables KFENCE before panic to avoid recursion with panic canary checks.

## Test/Build Signals
- Build with `CONFIG_KFENCE`, `CONFIG_PRINTK`, and architecture-specific KFENCE support.
- KUnit report tests should validate header strings, access lines, stack caller identification, object printing, and invalid-free/corruption formats.
- Boot-parameter tests should verify report, oops, and panic policy selection where safe to run.
