# Research: sources/linux/drivers/media/platform/qcom/venus/pm_helpers.h

## Purpose
`pm_helpers.h` defines the public power-management operations interface for Venus core, decoder, and encoder components. It also provides a small inline wrapper for per-instance load scaling.

## Important APIs/Data Structures
The main data structure is `struct venus_pm_ops`, a callback table with core-level operations (`core_get`, `core_put`, `core_power`), decoder operations (`vdec_get`, `vdec_put`, `vdec_power`), encoder operations (`venc_get`, `venc_put`, `venc_power`), per-instance codec-core power (`coreid_power`), and load scaling (`load_scale`). `POWER_ON` and `POWER_OFF` define callback arguments.

The exported function is `venus_pm_get(enum hfi_version version)`. `venus_pm_load_scale(inst)` calls `inst->core->pm_ops->load_scale()` when present.

## Control Flow
The header itself has no complex flow. Callers obtain `venus_pm_ops` once for the core HFI version, then invoke available callbacks during probe, runtime PM transitions, stream start/stop, and load updates. The inline load-scale helper returns success when no PM ops or no load-scale callback is installed.

## Dependencies
The header forward-declares `struct device` and `struct venus_core`; it also uses `struct venus_inst` and `enum hfi_version` from includers. The implementation is in `pm_helpers.c`.

## Integration Points
`vdec.c` uses decoder PM callbacks indirectly through runtime PM and `venus_pm_load_scale()`. Core setup uses `venus_pm_get()` to select v1, v3, or v4/v6 behavior. HFI transport suspend/resume depends on core power state maintained through these ops.

## Risks
Callbacks are optional, so users must check for NULL or use wrapper helpers. Passing the wrong `POWER_ON`/`POWER_OFF` value can invert clock or domain state. Since `venus_pm_load_scale()` silently returns zero without callbacks, missing load-scale support may appear as successful operation while clocks/bandwidth are not adjusted.

## Test/Build Signals
Compilation validates the ops signatures against `pm_helpers.c` and users. Runtime signals include successful PM callback selection for each HFI version, decoder runtime PM transitions, codec-core acquisition/release, and clock/bandwidth updates when active streams change.
