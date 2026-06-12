# Research: sources/linux/arch/arm/mm/cache-b15-rac.c
## Purpose
This file manages the Broadcom Brahma-B15/B53 read-ahead cache (RAC), a hardware prefetch/read-ahead block that sits after the integrated L2 cache. It wraps selected ARMv7 cache-flush operations so the RAC is disabled and flushed around maintenance sequences that the RAC does not transparently observe.

## Important APIs/Data Structures
- Global state: `b15_rac_base`, `rac_lock`, `rac_config0_reg`, `rac_flush_offset`, `b15_rac_flags`.
- Flags: `RAC_ENABLED`, `RAC_SUSPENDED`.
- Generated cache wrapper: `b15_flush_kern_cache_all()` from `BUILD_RAC_CACHE_OP`.
- Lifecycle hooks: `b15_rac_init`, `b15_rac_reboot_notifier`, `b15_rac_dying_cpu`, `b15_rac_dead_cpu`, `b15_rac_suspend`, `b15_rac_resume`.
- Syscore and reboot notifier objects.

## Control Flow
Initialization locates the BIU control block in DT, maps registers, identifies B15 vs B53 flush-register layout from CPU0 compatibility, registers reboot and CPU hotplug hooks, optionally registers syscore suspend/resume callbacks, and enables per-CPU RAC prefetching. During `b15_flush_kern_cache_all`, the code checks whether RAC is suspended; if not, it serializes with `rac_lock`, disables and flushes the RAC, runs the underlying `v7_flush_kern_cache_all()`, and then restores the prior RAC configuration. Reboot, CPU-offline, and suspend paths all force the RAC off early enough that cache hierarchy transitions remain coherent.

## Dependencies
It depends on DT helpers, CPU hotplug, syscore ops, reboot notifiers, raw MMIO register access, and the ARMv7 cache maintenance symbol `v7_flush_kern_cache_all`. Hardware register definitions come from `<asm/hardware/cache-b15-rac.h>`.

## Integration Points
`Makefile` includes this file for `CONFIG_CACHE_B15_RAC`. It integrates with the generic cache layer by overriding specific maintenance entry points expected by the B15 RAC header/interface, and it participates in system lifecycle events through cpuhp, reboot, and PM syscore registration.

## Risks
The main risk is cache incoherency if the RAC remains active across unsupported set/way or whole-cache operations. Hotplug and reboot transitions are especially sensitive because the RAC must be disabled before a CPU exits the coherency domain. Another risk is platform mismatch: the code warns that it only supports up to 4 CPUs and only known B15/B53 compatibles.

## Test/Build Signals
Build signal is `CONFIG_CACHE_B15_RAC`. Runtime signals include the `pr_info` banner on init, warnings if the RAC was unexpectedly enabled before Linux, and correct behavior across reboot, suspend/resume, and CPU offline events. There are no direct self-tests; failures would likely appear as coherency issues during maintenance operations.
