# Research: sources/linux/arch/arm/mm/proc-arm926.S

## Purpose
Implements ARM926EJ-S support with full cache/TLB maintenance, context-switch handling, idle sequencing that masks FIQ during I-cache disablement, and suspend/resume support.

## Important APIs/Data Structures
- `cpu_arm926_*` runtime hooks and `arm926_processor_functions`.
- Cache maintenance and DMA helpers tuned to the ARM926 cache model.
- `cpu_arm926_suspend_size`, `cpu_arm926_do_suspend`, `cpu_arm926_do_resume`.
- `arm926_crval` and `__arm926_proc_info`.

## Control Flow
- `__arm926_setup()` invalidates caches/TLBs, optionally forces writethrough mode, and combines `arm926_crval` into the returned control word.
- `cpu_arm926_do_idle()` temporarily disables I-cache and masks FIQs around `WFI`-style waiting.
- Context switches flush cache state, reload the translation base, and invalidate TLBs.
- Suspend/resume saves PID, domain, and control state and restores them through `cpu_resume_mmu`.

## Dependencies
- Shared macros from `proc-macros.S`.
- Abort handling via `v5tj_early_abort` and `legacy_pabort`.
- Helper tables `v4wbi_tlb_fns`, `v4wb_user_fns`, and `arm926_cache_fns`.

## Integration Points
- Registered for CPU ID `0x41069260`.
- Exposes Java/EDSP/fast-multiply HWCAP bits, so userspace capability reporting depends on this file.

## Risks
- FIQ masking inside idle is subtle; any change in interrupt-state assumptions could introduce hard-to-debug latency or wakeup issues.
- Writethrough-versus-writeback configuration remains a coherency-sensitive choice for older DMA hardware.

## Test/Build Signals
- `CONFIG_ARM_CPU_SUSPEND` and `CONFIG_CPU_DCACHE_WRITETHROUGH` both affect generated behavior.
- Runtime signals are correct CPU detection, coherent DMA, reliable idle/wakeup, and successful suspend/resume.
