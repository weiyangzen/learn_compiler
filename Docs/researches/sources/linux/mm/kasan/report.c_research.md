# Research: sources/linux/mm/kasan/report.c

## Purpose
`report.c` implements the common KASAN error-reporting path shared by generic, software-tag, and hardware-tag modes. It serializes reports, suppresses recursive instrumentation while printing, resolves common object/address context, honors `kasan.fault=` and `kasan_multi_shot`, and emits the final diagnostic text, stack dumps, trace event, taint, and optional panic.

## Important APIs and Data Structures
- Boot controls: `kasan.fault=report|panic|panic_on_write`, `kasan_multi_shot`, `kasan_flags`, `KASAN_BIT_REPORTED`, and `KASAN_BIT_MULTI_SHOT`.
- Report entry points: `kasan_report()`, `kasan_report_invalid_free()`, `kasan_report_async()` for hardware tag asynchronous faults, and `kasan_non_canonical_hook()` for shadow-fault address decoding.
- KUnit helpers: `kasan_save_enable_multi_shot()`, `kasan_restore_multi_shot()`, `kasan_kunit_test_suite_start()`, and `kasan_kunit_test_suite_end()`.
- Internal report state uses `struct kasan_report_info`, `struct kasan_track`, slab metadata from `struct kmem_cache`, `struct slab`, and the global `report_lock`.

## Control Flow
`kasan_report()` saves/restores user access state, rejects suppressed or duplicate reports, enters `start_report()`, fills `struct kasan_report_info`, calls `complete_report_info()`, prints the report, and exits through `end_report()`. `complete_report_info()` computes `first_bad_addr`, maps the reset-tag address to a slab/object when possible, determines allocation size, assigns invalid/double-free bug types, and delegates mode-specific enrichment to `kasan_complete_mode_report_info()`.

`print_report()` prints the top-line error, optional pointer/memory tags, address provenance, object allocation/free stacks, vmalloc/page details, and memory metadata rows around the bad address. `start_report()` disables trace-on-warning, lockdep, and KASAN checks; `end_report()` emits the trace event, unlocks, handles `panic_on_warn` and `kasan.fault`, taints the kernel, restores lockdep, and reenables checks.

## Dependencies
The file depends on KASAN mode hooks declared in `kasan.h`, slab helpers from `../slab.h`, stack depot printing, lockdep, ftrace error-report tracepoints, module/kernel address tests, vmalloc introspection, page dumping, user access save/restore, task stack helpers, and optional KUnit visibility exports.

## Integration Points
- Compiler instrumentation and allocator checks call into `kasan_report()` and `kasan_report_invalid_free()`.
- Mode-specific files provide `kasan_find_first_bad_addr()`, `kasan_get_alloc_size()`, `kasan_complete_mode_report_info()`, `kasan_metadata_fetch_row()`, `kasan_print_tags()`, and stack-frame printers.
- Slab allocation metadata is surfaced through `kasan_addr_to_slab()`, `nearest_obj()`, and cache/object fields.
- The generic Linux warning pipeline is used through `disable_trace_on_warning()`, `check_panic_on_warn()`, tainting, and `trace_error_report_end()`.

## Risks
- Report printing must suppress KASAN checks or it can recurse while touching poisoned memory; hardware tags require CPU-local suppression with preemption disabled.
- Single-shot reporting is global; KUnit and `kasan_multi_shot` intentionally override it and can change test behavior.
- Object state descriptions can be approximate in tag-based modes because bug type may be inferred from stack-ring history while metadata describes current memory state.
- The report lock is raw and IRQ-saving; any added printing or helper call must avoid paths that can deadlock under report context.
- `kasan_report()` accepts `size_t`; wrapped address ranges are classified as out-of-bounds by mode code and should not be normalized away.

## Test/Build Signals
- Build coverage should include `CONFIG_KASAN_GENERIC`, `CONFIG_KASAN_SW_TAGS`, `CONFIG_KASAN_HW_TAGS`, `CONFIG_KASAN_KUNIT_TEST`, and `CONFIG_KUNIT`.
- KASAN KUnit should exercise multi-shot save/restore, access reports, invalid/double frees, and non-KASAN test failure marking.
- Runtime signals include properly delimited reports, `trace_error_report_end(ERROR_DETECTOR_KASAN, ...)`, expected kernel taint, and correct `kasan.fault=` panic behavior.
