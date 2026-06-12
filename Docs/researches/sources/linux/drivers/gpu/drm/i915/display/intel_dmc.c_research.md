# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dmc.c

## Purpose
This file implements i915 Display Microcontroller firmware support. It selects the correct DMC firmware path for the display platform, asynchronously requests and parses the firmware blob, copies main and pipe DMC programs into MMIO-backed program storage, configures firmware-provided event handlers, manages runtime-PM gating while firmware is unavailable, exposes debug/snapshot state, and handles pipe DMC interrupts and adaptive DCB controls.

## Important APIs/Data Structures
- `enum intel_dmc_id` identifies the main DMC and per-pipe DMC firmware slots from `DMC_FW_MAIN` through `DMC_FW_PIPED`.
- `struct intel_dmc` is the private state hanging off `display->dmc.dmc`. It records the display pointer, async work item, firmware path and maximum size, parsed firmware version, DC6 tracking data, and one `dmc_fw_info` entry per DMC id.
- `struct dmc_fw_info` stores sanitized firmware MMIO writes, DMC program offset, start MMIO address, payload size in dwords, payload allocation, and package presence status.
- Firmware container structures model the CSS header, package header, per-stepping firmware table, and DMC header versions 1 and 3. These are parsed from raw `struct firmware` bytes.
- Public entry points include `intel_dmc_init()`, `intel_dmc_load_program()`, `intel_dmc_wait_fw_load()`, `intel_dmc_disable_program()`, `intel_dmc_enable_pipe()`, `intel_dmc_disable_pipe()`, `intel_dmc_suspend()`, `intel_dmc_resume()`, `intel_dmc_fini()`, debugfs/snapshot helpers, pipe event helpers, and DCB/PKGC helper functions.

## Control Flow
Initialization starts in `intel_dmc_init()`. If the platform supports DMC, it takes a runtime-PM wakeref to prevent runtime suspend while DMC is missing, allocates `struct intel_dmc`, chooses a default firmware path from platform/display version, applies the module parameter override or `/dev/null` disable case, stores the state in `display->dmc.dmc`, and queues `dmc_load_work_fn()`.

`dmc_load_work_fn()` requests the selected firmware and may fall back to an Alder Lake-P legacy path when the default is missing and no explicit firmware parameter was supplied. Successful loading calls `parse_dmc_fw()`, then `intel_dmc_load_program()`, drops the runtime-PM wakeref, logs the firmware version, and releases the firmware object. Failure leaves runtime PM disabled by retaining the wakeref.

Firmware parsing is layered. `parse_dmc_fw_css()` validates the CSS header size and records the version. `parse_dmc_fw_package()` validates package header version/length, clamps the firmware-info entry count, and calls `dmc_set_fw_offset()` to choose the first stepping-compatible payload per DMC id. `parse_dmc_fw_header()` validates v1/v3 DMC header length, MMIO count, allowed MMIO address ranges, firmware size, applies event-handler fixups, caches MMIO writes, and copies the payload. `parse_dmc_fw()` requires the main DMC payload to exist before accepting the blob.

Program loading writes DMC payload dwords with preemption disabled, then writes firmware-provided MMIO initialization values. Before loading it disables existing event handlers, applies platform clock-gating workarounds, optionally configures flip-queue W2 PTS selection on display version 20+, resets `dc_state`, and sets the DC state debug mask. Pipe enable paths may reload full pipe DMC programs or only MMIO state depending on display generation and pipe, reset flip queues, arm pipe DMC interrupts, and set the pipe DMC enable bit.

Suspend, wait, resume, and fini paths flush outstanding firmware work, reacquire or release runtime-PM references based on whether firmware is loaded, free per-DMC payloads, and clear `display->dmc.dmc`. Debug paths capture initialized/loaded/version state, print debugfs status, read residency counters, and track DC6 allowed counts. Interrupt handling acknowledges pipe DMC interrupts, sends pending flip-queue vblank events, reports ATS/GTT/error conditions, and reports firmware interrupt vectors.

## Dependencies
- Linux firmware loading, workqueues, debugfs, memory allocation, packed firmware layout handling, and DRM printing/vblank/event helpers.
- i915 display infrastructure: `intel_display`, platform/display version helpers, `intel_de_*` MMIO accessors, runtime power domains, CRTC state, flip queue reset, DSB writes, and display register definitions.
- Register/event definitions from `intel_dmc_regs.h` and public declarations from `intel_dmc.h`.

## Integration Points
- Driver probe/runtime setup calls `intel_dmc_init()` and must later call wait/suspend/resume/fini at the correct lifecycle points.
- Display power management depends on main DMC firmware; failure to load intentionally blocks runtime suspend.
- Modeset/pipe enable code uses `intel_dmc_enable_pipe()` and `intel_dmc_disable_pipe()` to control per-pipe DMC firmware and flip-queue interrupt behavior.
- DC balance, PKG C-state workarounds, delayed-vblank exit, and adaptive DCB programming are exposed as helper APIs used by other display subsystems.
- Debugfs `i915_dmc_info` and snapshot helpers integrate with diagnostics and error-state reporting.

## Risks
- Firmware parsing is security- and stability-sensitive: malformed lengths, offsets, MMIO counts, or address ranges must be rejected before raw firmware data is copied or written to MMIO.
- Runtime-PM behavior deliberately depends on the wakeref being held on load/parse failure. Accidental wakeref release would allow suspend without working DMC; accidental retention after success would prevent expected power savings.
- Event handler fixups and default disabling are platform-specific. Regressions can break HRR, flip queue, delayed vblank handling, or DC transitions only on certain firmware/platform combinations.
- Pipe DMC state retention differs by generation and pipe; incorrect reload policy can leave stale or lost firmware state after power-gating.
- Interrupt handling mutates `crtc->flipq_event` under DRM event locking; missing synchronization would affect vblank event delivery.

## Test/Build Signals
- Build signals include successful compilation against firmware layout structs, register macros, display platform helpers, and public prototypes in `intel_dmc.h`.
- Boot/runtime logs report firmware request failures, parse failures, fallback path use, and successful load with version.
- `debugfs` file `i915_dmc_info` shows initialized/loaded state, firmware path/version, pipe firmware presence, DC residency counters, program base, SSP base, and HTP values.
- Runtime validation uses `assert_dmc_loaded()` warnings for mismatched program storage or MMIO initialization values.
- Display power-management testing should cover runtime suspend/resume, DC5/DC6 residency, system suspend/resume, pipe enable/disable, PSR interactions on display version 12, flip-queue completion interrupts on display version 20+, and platform-specific firmware fallback.
