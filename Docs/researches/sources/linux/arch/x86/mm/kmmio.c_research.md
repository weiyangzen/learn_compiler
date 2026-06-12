# Research: sources/linux/arch/x86/mm/kmmio.c

## Purpose
Implements kernel MMIO fault probes by temporarily making targeted MMIO pages non-present, catching page faults on access, single-stepping the faulting instruction, and invoking per-probe pre/post callbacks. This is the low-level engine used by mmiotrace.

## Important APIs/data structures
- `struct kmmio_probe`: external probe descriptor consumed here.
- Internal state:
  - `struct kmmio_fault_page`: tracks an armed page, its original present bits, reference count, and delayed-release state.
  - `struct kmmio_context`: per-CPU active single-step context.
  - `kmmio_page_table[]`, `kmmio_probes`, `kmmio_lock`, `kmmio_count`.
- Main APIs: `register_kmmio_probe()`, `unregister_kmmio_probe()`, `kmmio_handler()`, `kmmio_init()`, `kmmio_cleanup()`.
- Trap completion path: `post_kmmio_handler()` via die notifier `kmmio_die_notifier()`.

## Control flow
Probe registration adds the probe to the RCU-visible probe list and arms every covered page. Arming means `clear_page_presence()` finds the relevant PTE/PMD, saves the original entry bits, clears or invalidates presence, and flushes that kernel TLB entry.

When a page fault occurs, `kmmio_handler()` runs from the page-fault path with interrupts disabled. It takes an RCU-sched read lock, finds the fault page and probe, rejects recursive/nested active contexts, stores per-CPU stepping state, runs the probe pre-handler, enables trap-flag single stepping, restores page presence, and returns `1` to consume the fault. The actual instruction then executes once. The subsequent debug trap is intercepted by the die notifier, which calls `post_kmmio_handler()`: it runs the post-handler, rearms the page if still referenced, restores flags, drops the RCU lock, and suppresses normal debug processing when appropriate.

Unregistration decrements page reference counts, disarms pages whose refcount reaches zero, removes the probe from the RCU list, and schedules delayed removal/freeing of fault-page objects after an RCU grace period to avoid races with in-flight fault handlers.

## Dependencies
- x86 page-table walkers and atomic PTE/PMD mutation helpers.
- RCU, per-CPU state, low-level die notifier/debug trap plumbing.
- mmiotrace-facing probe callbacks and exported `is_kmmio_active()` ecosystem.
- TLB flush primitives and single-step trap semantics.

## Integration points
- Invoked from `fault.c` through `kmmio_fault()`.
- Serves as the backend for `mmio-mod.c` / mmiotrace by providing generic page-fault-based MMIO probes.
- Registers a die notifier to receive debug-trap completions for single-step handling.

## Risks
- Runs in extremely fragile contexts: page fault and debug trap paths with interrupts disabled, often treated like NMI context.
- The design intentionally tolerates missed events on other CPUs while one CPU single-steps a probe page; accuracy depends on single-CPU tracing or hotplugging others offline.
- Recursive hits or early probe removal races are guarded with warnings/emergency logs, but logic mistakes here can quickly become crashes or stuck pages.

## Test/build signals
- Runtime signals are probe registration success, mmiotrace event capture, and absence of warnings about unexpected debug traps, double-arm, or leaked page tables at cleanup.
- Useful validation includes mapping/unmapping traced MMIO regions, concurrent CPU access scenarios, and probe teardown under load.
