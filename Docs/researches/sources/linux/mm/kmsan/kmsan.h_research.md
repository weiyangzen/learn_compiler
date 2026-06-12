# Research: sources/linux/mm/kmsan/kmsan.h

## Purpose

`kmsan.h` is the private header for the KMSAN runtime. It defines shared constants, metadata pointer types, origin encoding helpers, runtime recursion guards, internal API declarations, and address-class helpers used by all KMSAN implementation files.

## Important APIs/Data Structures

- Origin constants `KMSAN_ALLOCA_MAGIC_ORIGIN`, `KMSAN_CHAIN_MAGIC_ORIGIN`, `KMSAN_ORIGIN_SIZE`, `KMSAN_MAX_ORIGIN_DEPTH`, and `KMSAN_STACK_DEPTH` define origin representation and reporting limits.
- Poison flags `KMSAN_POISON_NOCHECK`, `KMSAN_POISON_CHECK`, and `KMSAN_POISON_FREE` control whether metadata writes validate backing storage and whether the UAF bit is set.
- `struct shadow_origin_ptr` returns paired shadow/origin addresses to compiler instrumentation.
- `enum kmsan_bug_reason` distinguishes generic uninitialized use, copy-to-user leaks, and USB submission leaks.
- `kmsan_get_context()`, `kmsan_in_runtime()`, `kmsan_enter_runtime()`, and `kmsan_leave_runtime()` manage recursion and interrupt/NMI behavior.
- `kmsan_extra_bits()`, `kmsan_uaf_from_eb()`, and `kmsan_depth_from_eb()` encode/decode origin-chain metadata in Stack Depot extra bits.
- Internal declarations cover metadata propagation, poisoning, checking, reporting, task initialization, vmalloc page lookup, and page metadata setup.

## Control Flow

Runtime callers use `kmsan_in_runtime()` to decide whether to skip work that could recurse into instrumented code. If work proceeds, they call `kmsan_enter_runtime()` before operations such as allocation, Stack Depot calls, or metadata updates, then `kmsan_leave_runtime()` afterward. Context is selected from `current->kmsan_ctx` in task context or from per-CPU state in interrupt context.

Origin extra bits are packed with the use-after-free flag in bit 0 and origin-chain depth above it. This compact encoding lets reports distinguish ordinary uninitialized use from after-free use while limiting chained storage.

## Dependencies

The header depends on task, interrupt, NMI, stack tracing, Stack Depot, page-table, printk, scheduler, and KMSAN public headers. It also relies on architecture-defined address constants such as `MODULES_VADDR`, `MODULES_END`, `VMALLOC_START`, and `VMALLOC_END`.

## Integration Points

All KMSAN `.c` files include this header. It is the internal boundary between compiler instrumentation wrappers, allocator/device hooks, boot initialization, metadata mapping, and report generation. The public `linux/kmsan.h` API is complemented by this private runtime contract.

## Risks

Incorrect recursion accounting can either suppress real checks or allow infinite sanitizer recursion. Interrupt and NMI handling is conservative, so changes can alter missed-event behavior. Stack Depot extra-bit encoding must fit `STACK_DEPOT_EXTRA_BITS`, and depth/UAF bit interpretation must stay consistent across origin creation and reporting. Address-class helpers are architecture-sensitive.

## Test/Build Signals

The strongest signals are successful compilation of all KMSAN runtime files against this header, boot without `KMSAN_WARN_ON()` recursion warnings, UAF reports showing the correct bug type, and long-origin-chain tests respecting `KMSAN_MAX_ORIGIN_DEPTH`.
