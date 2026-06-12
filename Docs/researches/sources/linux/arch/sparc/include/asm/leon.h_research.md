# Research: sources/linux/arch/sparc/include/asm/leon.h

## Purpose
Aggregates LEON-specific MMU, cache, IRQ, SMP, and platform helper definitions for the SPARC32 LEON family.

## Important APIs/Data Structures
- MMU register offsets, diagnostic flag masks, IRQ masks, memory-controller bits, and page-table geometry macros.
- Inline physical-bypass register accessors `leon_store_reg()` and `leon_load_reg()`.
- Inline cache/snooping helpers such as `sparc_leon3_get_dcachecfg`, `sparc_leon3_enable_snooping`, `sparc_leon3_disable_cache`, and CPU ID extraction via `sparc_leon3_asr17`.
- Prototypes for MMU switching, cache/TLB flushes, IRQ construction, timer/node init, LEON SMP bringup, and per-CPU IRQ routing.
- `struct leon3_cacheregs`.

## Control Flow
Platform init uses the bypass helpers and config macros to interrogate or program LEON system-control registers, then installs IRQ/timer/SMP hooks. Memory-management code also derives page-table shifts and validity checks from the LEON page-size configuration macros here.

## Dependencies
- Implicitly depends on LEON ASI definitions, page macros, IRQ core, and OF device-tree code.
- Some content is gated by `CONFIG_SMP`.

## Integration Points
LEON-specific MMU code, cache maintenance, interrupt setup, timer bringup, CPU hotplug/boot, and device-tree discovery all share this header.

## Risks
The file mixes register definitions, MMU layout policy, and runtime helper declarations, so edits can have wide blast radius. There is also a suspicious `#define LEON_PAGE_SIZE_LEON 2)` typo in the 16K branch, which is a concrete maintenance hazard.

## Test/Build Signals
Build signal is successful LEON platform kernel compilation, especially LEON MMU/SMP code. Runtime signals are correct cache/MMU behavior, CPU ID detection, timer interrupts, and multicore bringup on LEON hardware.
