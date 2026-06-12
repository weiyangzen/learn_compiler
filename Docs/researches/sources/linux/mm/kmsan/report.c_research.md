# Research: sources/linux/mm/kmsan/report.c

## Purpose

`report.c` formats and emits KMSAN diagnostics. It prints the current use stack, reconstructs origin chains from Stack Depot, classifies bug types such as uninitialized use or kernel info leak, taints the kernel, and optionally panics when configured.

## Important APIs/Data Structures

- `kmsan_report_lock` serializes report text and protects `report_local_descr`.
- `panic_on_kmsan` is exported and controlled by the `kmsan.panic` module parameter.
- `get_stack_skipnr()` hides internal `__msan_*` and `kmsan_*` frames from displayed stacks.
- `pretty_descr()` strips compiler-generated local variable descriptors down to a readable variable name.
- `kmsan_print_origin()` prints origins for ordinary allocations, stack allocas, and chained stores.
- `kmsan_report()` is the main reporting entry point used by memory checking and compiler warning hooks.

## Control Flow

`kmsan_report()` first rejects disabled runtime, recursive runtime entry, per-task disabled depth, and empty origins. It enters runtime, saves user-access state, locks reporting, classifies the bug based on `enum kmsan_bug_reason` plus the origin UAF bit, captures the current stack, skips sanitizer frames, and prints the report header and stack.

It then calls `kmsan_print_origin()`. Origin printing repeatedly fetches Stack Depot entries: alloca origins print the local variable and creator PCs; chain origins print the intermediate store stack and continue to the previous origin; ordinary origins print the creation stack. Finally the report prints byte range/address/user-address details, dump-stack metadata, taints the kernel, optionally panics, and restores state.

## Dependencies

This file depends on Stack Depot fetch/extra-bit APIs, stack tracing, console/printk, module parameters, user access save/restore, taint handling, and KMSAN origin constants and helpers from `kmsan.h`.

## Integration Points

`core.c` calls `kmsan_report()` from `kmsan_internal_check_memory()`. `instrumentation.c` calls it from `__msan_warning()`. USB and copy-to-user paths influence report reason through `hooks.c`. KUnit tests inspect report headers via console tracepoints and temporarily override `panic_on_kmsan`.

## Risks

Reporting itself must avoid recursion and allocation-heavy paths. Stack Depot entries may be unavailable or truncated, and origin chains are intentionally capped, so diagnostics can be incomplete. `pretty_descr()` assumes the compiler descriptor format used for KMSAN allocas. Holding the raw spinlock while printing serializes output but requires care around functions that might recurse or sleep.

## Test/Build Signals

KUnit tests validate report classifications including `uninit-value` and `use-after-free`; copy-to-user and USB reasons should produce the info-leak variants. Long-origin-chain tests validate capped chain reporting. Build signals include the `kmsan.panic` parameter and exported `panic_on_kmsan` symbol.
