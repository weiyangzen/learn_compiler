# Research: sources/linux/lib/raid/xor/xor-core.c

## Purpose

Implements the public RAID XOR API, template registration, benchmarking, and static-call dispatch.

## Important APIs and Data Structures

- Exports `xor_gen()`.
- Defines static call `xor_gen_impl`, `template_list`, `forced_template`, `xor_register()`, `xor_force()`, `do_xor_speed()`, `calibrate_xor_blocks()`, `xor_init()`, and `xor_exit()`.

## Control Flow

- `xor_init()` calls `arch_xor_init()`, then either installs a forced template, calibrates immediately for modules, or installs a temporary built-in default.
- Built-in kernels run `calibrate_xor_blocks()` later via `__initcall`, benchmark registered templates over 4 KiB buffers, and update the static call to the fastest implementation.
- `xor_gen()` validates context/length invariants with warnings and dispatches through the static call.

## Dependencies

- Depends on module, allocation, jiffies/ktime, preemption, static call, and `<linux/raid/xor.h>`.
- Includes an architecture `xor_arch.h` when `CONFIG_XOR_BLOCKS_ARCH` is set, otherwise registers generic templates.

## Integration Points

- This is the integration point used by md/RAID5 and tests.
- All architecture-specific templates flow through `xor_register()` or `xor_force()` into this dispatcher.

## Risks

- If no template is registered, early default selection would dereference null; arch initialization must always provide at least one implementation.
- Benchmarking disables preemption and uses timing loops, so it must remain bounded and init-only.
- Static-call updates must happen before public users rely on the API.

## Test and Build Signals

- Build signal is successful linkage of all selected template objects.
- Runtime signals include boot speed logs, selected-template messages, no `xor_gen()` WARNs for valid callers, and `xor_kunit` passing.
