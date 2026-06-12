# Research: sources/linux/drivers/gpu/drm/i915/gvt/display.c

## Purpose
`display.c` emulates virtual display plumbing for GVT vGPUs. It provides virtual DP monitor EDID/DPCD data, programs virtual display registers for monitor presence, emulates hotplug and vblank events, and initializes, resets, and cleans display state.

## Important APIs and Data Structures
Public APIs are `pipe_is_enabled()`, `vgpu_update_vblank_emulation()`, `intel_vgpu_emulate_vblank()`, `intel_vgpu_emulate_hotplug()`, `intel_vgpu_init_display()`, `intel_vgpu_reset_display()`, and `intel_vgpu_clean_display()`. Important static data includes `virtual_dp_monitor_edid` and `dpcd_fix_data`. Internal helpers include `get_edp_pipe()`, `edp_pipe_is_enabled()`, `emulate_monitor_status_change()`, `setup_virtual_dp_monitor()`, `clean_virtual_dp_monitor()`, and `vblank_timer_fn()`.

## Control Flow
Display initialization creates virtual I2C/EDID state and sets up a virtual DP monitor on platform-selected ports, usually PORT_D for SKL/KBL/CFL/CML and PORT_B otherwise. Setup allocates EDID and DPCD storage, sets refresh rate, initializes an hrtimer, and calls monitor-status emulation. Monitor emulation clears old virtual registers, then sets platform-specific hotplug, PHY, PLL, DDI, transcoder, and plane state. Vblank timer callbacks request GVT service; service handling calls `intel_vgpu_emulate_vblank()`, which increments frame counters and triggers virtual vblank/flip events for enabled pipes.

## Dependencies
The file depends on display register definitions, platform predicates, virtual MMIO accessors, GVT event injection, hrtimers, EDID/I2C initialization, and display helper macros for pipe iteration and register offsets.

## Integration Points
Guest display driver probing observes virtual EDID, DPCD, hotplug bits, DDI state, and vblank events established here. The command parser sets flip-done bits consumed during vblank emulation. KVMGT service requests schedule vblank emulation work from the hrtimer.

## Risks
Platform-specific register programming is broad and brittle; unsupported platforms may not get correct hotplug/display state. Some M/N values are hard-coded with TODOs. Vblank period math depends on `vrefresh_k`. Cleanup must cancel timers and free per-port allocations. The BXT and SKL-family paths have separate register assumptions.

## Test and Build Signals
Runtime signals include guest detection of a virtual monitor, successful mode setting, vblank interrupts, flip completion, and hotplug behavior. Build signals include correct resolution of display register macros and helper APIs.
