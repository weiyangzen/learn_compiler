# Research: sources/linux/arch/arm/mm/proc-arm1026.S

## Purpose
Adds ARM1026EJ-S processor support, including cache/MMU maintenance plus suspend/resume state handling for this v5TEJ core.

## Important APIs/Data Structures
- Standard `cpu_arm1026_*` hooks and the `arm1026_processor_functions` table.
- Suspend state interface `cpu_arm1026_suspend_size`, `cpu_arm1026_do_suspend`, and `cpu_arm1026_do_resume`.
- `arm1026_crval` and `__arm1026_proc_info`.
- `define_processor_functions arm1026, dabort=v5tj_early_abort, pabort=legacy_pabort`.

## Control Flow
- `__arm1026_setup()` clears caches/TLBs and builds the control-register value for the boot path.
- Runtime context switches and PTE updates follow the family pattern of flushing, TTBR programming, and cleaning the updated PTE.
- Suspend saves PID, domain, and control state; resume invalidates caches/TLBs, restores those registers, reloads the translation table base, and jumps into `cpu_resume_mmu`.

## Dependencies
- Shared macros from `proc-macros.S` and common resume helper `cpu_resume_mmu`.
- v4/v5 cache/TLB/user helper tables plus `v5tj_early_abort`.

## Integration Points
- CPU detection key is the `__arm1026_proc_info` entry for `0x4106a260`.
- Advertises extra HWCAP bits including fast multiply, EDSP, and Java support.

## Risks
- Suspend/resume depends on preserving exactly the register set this core needs; any missing CP15 state would surface only across power transitions.
- Legacy abort and page-table programming conventions still apply, so this file is not interchangeable with newer ARMv6/v7 shells.

## Test/Build Signals
- Build is additionally gated by `CONFIG_ARM_CPU_SUSPEND` for the suspend code.
- Runtime validation includes CPU match, context-switch stability, and successful suspend/resume cycles.
