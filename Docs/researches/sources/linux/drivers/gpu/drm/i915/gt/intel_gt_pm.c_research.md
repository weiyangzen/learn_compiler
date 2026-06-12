# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gt_pm.c

## Purpose
This file manages GT power-management lifecycle: wakeref park/unpark, awake-time accounting, suspend/resume/runtime PM, RC6/RPS/LLC enablement, hardware sanitization, and user forcewake preservation.

## Important APIs/data structures
Public functions include `intel_gt_pm_init_early`, `intel_gt_pm_init`, `intel_gt_pm_fini`, `intel_gt_resume_early`, `intel_gt_resume`, `intel_gt_suspend_prepare`, `intel_gt_suspend_late`, `intel_gt_runtime_suspend`, `intel_gt_runtime_resume`, and `intel_gt_get_awake_time`. It uses `gt->wakeref`, `gt->awake`, `gt->stats`, `gt->user_wakeref`, `gt->rc6`, `gt->rps`, `gt->llc`, and `gt->uc`.

## Control flow
Early init initializes the GT wakeref and seqcount-protected awake stats. Unpark grabs the display GT IRQ power domain, unparks RC6/RPS/PMU/GuC busyness, schedules request retirement, and starts timing. Park stops timing, parks requests and subsystems, synchronizes interrupts, and asynchronously drops the display power well. Resume sanitizes hardware, grabs a GT PM ref and forcewake, reinitializes HW/uc/RPS/LLC/engines/RC6, resumes uc, restores user forcewake, and marks bind context ready. Suspend prepares by making bind context unready, preserving user forcewake, and waiting for idle; late suspend disables PM features except for s2idle.

## Dependencies
It depends on listed GT PM, MCR, clock, request, print, and core headers, plus display power, reset/engine, RC6/RPS/LLC, wakeref, and PXP PM support.

## Integration points
GT init calls PM init and resume. Driver removal and system/runtime PM invoke suspend/resume paths. Request retirement is parked/unparked with GT activity.

## Risks
Wakeref imbalance can leave GT permanently awake or powered off while in use. Suspend idle timeout wedges the GT if work cannot drain. Hardware sanitization must coordinate with GuC reset and MCR semaphore cleanup.

## Test/build signals
Build coverage validates PM API usage. Runtime signals include clean suspend/resume/runtime PM, stable `intel_gt_get_awake_time`, no wakeref leaks, no unexpected wedges, and lockdep-clean stats updates.
