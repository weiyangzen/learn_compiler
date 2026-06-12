# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_rc6.c

## Purpose
`intel_rc6.c` manages RC6 low-power GPU residency states. It checks platform/BIOS support, initializes power context storage, programs generation-specific RC6 thresholds and power-gating controls, manages runtime-PM interaction, disables/sanitizes RC6 during reset/suspend, and reports residency counters.

## Important APIs/Data Structures
- Public lifecycle: `intel_rc6_init()`, `intel_rc6_sanitize()`, `intel_rc6_enable()`, `intel_rc6_disable()`, and `intel_rc6_fini()`.
- Park/unpark controls: `intel_rc6_park()` and `intel_rc6_unpark()` switch between direct/manual RC6 targeting and automatic timers.
- Residency APIs: `intel_rc6_residency_ns()`, `intel_rc6_residency_us()`, and `intel_rc6_print_residency()`.
- `intel_check_bios_c6_setup()` caches BIOS C6 state on platforms that require it.
- Internal enable paths cover Gen6, Gen8, Gen9, Gen11+, Valleyview, and Cherryview.

## Control Flow
Initialization takes a runtime-PM wakeref to keep the GPU awake until RC6 is safe, checks hardware/BIOS support, initializes residency register selection, handles VLV/CHV power context setup, disables RC6, then marks support. Enable grabs forcewake, writes generation-specific thresholds and power-gating policy, stores `ctl_enable`, applies corruption workarounds, releases forcewake, checks for PCTX corruption, drops the wakeref, and marks enabled. Park writes RC state targets for manual RC6 entry; unpark restores automatic control. Residency reads forcewake-protected counters, handles VLV/CHV 40-bit split counters or 32-bit counters elsewhere, tracks wraparound with previous/current software copies, and converts units to ns/us.

## Dependencies
The file depends on PM runtime, uncore forcewake/MMIO, pcode, RPS/clock helpers, VLV clock, GEM stolen/region allocation for power contexts, vGPU detection, GuC RC integration, platform workarounds, and DRM seq/debug output.

## Integration Points
GT power management calls RC6 init/enable/park/unpark/disable/fini. Reset/sanitize paths disable RC6 to avoid undefined power-context state during engine reset. Debugfs or seq-file status paths call residency reporting. GuC RC can take control of RC6 entry/exit on supported configurations.

## Risks
Incorrect BIOS support detection can enable RC6 on unsafe platforms. Losing the runtime-PM wakeref too early can let the GPU enter RC6 before state is saved. Residency counter wrap handling requires sufficiently frequent reads. PCTX corruption workarounds can disable runtime PM. Media GT and MTL C6 paths have separate registers and BIOS-state restoration requirements.

## Test/Build Signals
Build requires many platform register definitions and PM helpers. Runtime signals include RC6 enabling, park/unpark transitions, residency counter growth, and no wake/forcewake timeouts. Conditional selftest coverage is included via `selftest_rc6.c`.
