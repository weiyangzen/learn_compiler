# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_snapshot.c

## Purpose
`intel_display_snapshot.c` captures a compact diagnostic snapshot of display configuration, runtime information, module parameters, DMC state, and display IRQ state. The snapshot can later be printed or freed, making it useful for error capture paths where live state may change after the fault.

## Important APIs/data structures
The exported functions are `intel_display_snapshot_capture()`, `intel_display_snapshot_print()`, and `intel_display_snapshot_free()`. The private `struct intel_display_snapshot` stores the owning `struct intel_display *`, copies of `intel_display_device_info`, `intel_display_runtime_info`, and `intel_display_params`, plus pointers to `intel_dmc_snapshot` and `intel_display_irq_snapshot`.

## Control flow
Capture allocates the snapshot with `GFP_ATOMIC`, records the display pointer, copies immutable/runtime display info, copies display parameters, then captures IRQ and DMC snapshots. Printing checks for NULL, prints display device info and params, then prints IRQ and DMC snapshots. Freeing checks for NULL, frees copied params, frees IRQ and DMC snapshot allocations, and frees the snapshot.

## Dependencies
This file depends on display device info helpers, display parameters, DMC snapshot helpers, display IRQ snapshot helpers, DRM printer support, and slab allocation. `GFP_ATOMIC` implies it may be used in constrained contexts.

## Integration points
The snapshot is intended for diagnostic/error-reporting code that needs display state alongside broader GPU state. It delegates subsystem-specific capture and print behavior to DMC and IRQ modules rather than duplicating their details.

## Risks
Only shallow data selected by this file is captured; live structures reachable through `snapshot->display` are not frozen. Allocation failure returns NULL and callers must handle missing display diagnostics. Snapshot free assumes `irq` and `dmc` snapshots can be released with `kfree()`, matching their capture allocation contract.

## Test/build signals
Build signals include struct and helper availability. Runtime signals include successful error-state capture in atomic context, readable output from `drm_printer`, no leaks from repeated capture/free, and graceful behavior when allocation or nested snapshot capture fails.
