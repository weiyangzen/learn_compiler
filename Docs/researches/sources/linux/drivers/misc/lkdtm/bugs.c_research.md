# Research: sources/linux/drivers/misc/lkdtm/bugs.c

## Purpose

This file defines LKDTM crash and bug triggers for general kernel failure modes: panics, BUG/WARN paths, stack exhaustion and corruption, lockups, arithmetic and bounds bugs, list corruption, stack guard pages, SMEP pinning, double fault, and arm64 PAC corruption.

## Important APIs/Data Structures

- `lkdtm_bugs_init()` initializes the recursive stack-exhaustion depth from a module parameter.
- Individual `lkdtm_*` functions implement each named crashtype.
- `recursive_loop()` intentionally consumes stack with compiler-resistant volatile stack frames.
- Test support globals track warning counts, stack offsets, stack canary observations, and lock state.
- Local structures model list corruption and bounds-check targets, including flexible arrays and `__counted_by`/`__counted_by_ptr` cases.
- `crashtypes[]` registers all bug triggers, and `bugs_crashtypes` exports the category to LKDTM core.

## Control Flow

- LKDTM core invokes a selected crashtype function from `bugs_crashtypes`.
- Simple triggers directly call `panic()`, `BUG()`, `WARN()`, null stores, infinite loops, or lockup loops.
- Hard IRQ variants arm an on-stack hrtimer and spin until the timer callback panics or BUGs.
- Stack tests recurse, overwrite local stack objects, report stack randomization/canary state, or read guard pages.
- Bounds tests allocate objects, perform in-bounds accesses, then intentionally access past expected limits to check UBSAN or compiler instrumentation.
- List tests corrupt `next` pointers before list operations to verify list-hardening detection.
- Architecture-specific tests conditionally exercise x86 SMEP pinning, x86-32 double fault, and arm64 pointer authentication behavior.

## Dependencies

- LKDTM core declarations from `lkdtm.h`, hrtimers, scheduler/task stack APIs, stop_machine, CPU hotplug read locks, list APIs, slab allocation, uaccess-related includes, and architecture-specific CR4/GDT/PAC helpers.
- Many tests depend on optional configs such as `CONFIG_STACKPROTECTOR`, `CONFIG_UBSAN_BOUNDS`, `CONFIG_LIST_HARDENED`, `CONFIG_VMAP_STACK`, `CONFIG_ARM64_PTR_AUTH_KERNEL`, and architecture support.

## Integration Points

- Exposes named crashtypes consumed by LKDTM debugfs/sysfs trigger mechanisms in core code.
- Uses `pr_expected_config()` and `lkdtm_kernel_info` from LKDTM core to explain expected failures or missing mitigations.
- Architecture-specific branches make some tests expected failures on unsupported platforms.

## Risks

- These functions intentionally crash, hang, corrupt memory, or destabilize the kernel; they must only run in test environments.
- Some tests rely on compiler frame layout, stack protector placement, and generated instruction sequences, so compiler changes can alter outcomes.
- The spinlock test intentionally exits while holding a lock and must be invoked with care.
- The source snapshot contains an extra closing brace after stack canary reporting, which is a build risk if not balanced elsewhere.

## Test/Build Signals

- Build signal: LKDTM with this object should expose the `bugs` crashtype category.
- Runtime success is often a crash, trap, WARN, watchdog, or mitigation report rather than normal return.
- Expected configuration messages identify missing hardening options when a trigger survives.
- Architecture-gated tests print `XFAIL` or `FAIL` when run on unsupported or unprotected systems.
