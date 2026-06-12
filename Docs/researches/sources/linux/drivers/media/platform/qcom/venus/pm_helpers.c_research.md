# Research: sources/linux/drivers/media/platform/qcom/venus/pm_helpers.c

## Purpose
`pm_helpers.c` implements Venus power, clock, interconnect bandwidth, power-domain, reset, codec-core selection, and load-scaling support across HFI v1, v3, v4, and v6 platforms. It publishes version-specific `venus_pm_ops` tables used by core and decoder/encoder devices.

## Important APIs/Data Structures
The public API is `venus_pm_get(enum hfi_version version)`. Static `venus_pm_ops` instances provide callbacks for core resource acquisition, core power, decoder/encoder resource acquisition and power, per-instance codec-core power, and load scaling.

Important helper groups include core clock get/enable/disable/rate setting, vcodec clock get/enable/disable, bandwidth voting (`load_scale_bw()`), v1 load scaling, v3 wrapper codec power control, v4/v6 power-domain and codec-core management, OPP table setup, reset control, and per-instance frequency calculation. `legacy_binding` selects old v4 device-tree behavior without codec power-domain lists.

## Control Flow
At probe/setup time, `venus_pm_get()` selects ops by HFI version. `core_get_v1()` and `core_get_v4()` gather clocks, OPP setup, resets, and power domains. `core_power_v4()` resumes the core power domain, resets hardware, and enables clocks on power-on; on power-off it drops OPP votes, disables clocks, resets, and releases the domain.

Runtime scaling computes macroblocks per second per instance, translates that into bandwidth votes, and calculates per-core frequency demand from VPP/VSP/low-power frequency factors. For v4/v6, `decide_core()` chooses a codec core or low-power mode based on current load and OPP maximum, then `acquire_core()` and `release_core()` power codec cores on/off with usage counts.

## Dependencies
The file depends on Linux clock, interconnect, OPP, runtime PM, generic PM domains, reset, polling, and V4L2 mem2mem APIs. It uses capability helpers from `hfi_parser.h`, register offsets from `hfi_venus_io.h`, and platform frequency wrappers from `hfi_platform.h`.

## Integration Points
Core code stores the selected ops in `core->pm_ops`. `vdec.c` calls decoder runtime PM wrappers and uses `venus_pm_load_scale()` while starting/reconfiguring streams. HFI transport suspend/resume relies on hardware state helpers coordinated with these PM ops. Platform frequency data from v4/v6 tables feeds `calculate_inst_freq()` and `decide_core()`.

## Risks
Power sequencing is variant-sensitive. Legacy binding is a file-global flag, which is risky if multiple Venus cores with different bindings coexist. Codec-core usage counts and `inst->core_acquired` must stay balanced across start, stop, error, and release paths. Frequency and bandwidth votes depend on accurate frame size, FPS, payload, bit depth, and low-power state. Several PM calls return negative errors that must be unwound carefully to avoid clocks or domains left enabled.

## Test/Build Signals
Build signals include successful use of clock, OPP, reset, and PM-domain APIs for configured kernels. Runtime signals include clean runtime resume/suspend, successful codec-core power transitions, no overload warnings under supported loads, expected interconnect bandwidth votes, no reset/power-domain timeouts, and clock-rate changes matching active decode/encode sessions.
