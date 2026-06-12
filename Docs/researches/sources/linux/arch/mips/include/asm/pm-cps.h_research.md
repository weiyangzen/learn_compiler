# Research: sources/linux/arch/mips/include/asm/pm-cps.h

## Purpose
This header defines the public interface for CPS-style MIPS power-management states. It describes which low-power modes exist and exposes helpers to query and enter them.

## Important APIs/Data Structures
The main data structure is `enum cps_pm_state`, with `CPS_PM_NC_WAIT`, `CPS_PM_CLOCK_GATED`, and `CPS_PM_POWER_GATED`. The key APIs are `cps_pm_support_state()` and `cps_pm_enter_state()`. The `coupled_coherence` macro summarizes whether per-core state transitions must be coordinated across hardware threads in the same core.

## Control Flow
There is minimal logic in the header itself. Compile-time selection sets `coupled_coherence` based on CPU family and MIPS MT support. Runtime clients first query `cps_pm_support_state(state)` and then call `cps_pm_enter_state(state)` if they want to transition into the chosen low-power state.

## Dependencies
This header depends on config symbols such as `CONFIG_CPU_MIPSR6` and `CONFIG_MIPS_MT`, plus runtime CPU feature indicators like `cpu_has_vp` and `cpu_has_mipsmt` that are expected to exist in the wider MIPS platform code.

## Integration Points
Suspend, idle, or platform PM code can include this header to share a single state vocabulary and entry API. The comment about CM/CPC behavior is significant: callers on multithreaded cores must coordinate entry timing when coherence or power is controlled per core rather than per VPE.

## Risks
The key risk is misuse of `cps_pm_enter_state()` on coupled cores. If callers treat the transition as per-thread when the hardware requires per-core synchronization, low-power entry or exit can fail unpredictably.

## Test/Build Signals
Build signals are limited to the exported enum and prototypes. Runtime signals would come from successful state entry/exit on supported systems and from platform code correctly checking `cps_pm_support_state()` before attempting a transition.
