# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dmc.h

## Purpose
This header declares the public DMC and pipe DMC interface used by the i915 display driver. It hides the private firmware state in `intel_dmc.c` while exposing lifecycle, program loading, pipe enablement, event control, debug, snapshot, and adaptive DCB helpers to the rest of the display subsystem.

## Important APIs/Data Structures
- Lifecycle APIs: `intel_dmc_init()`, `intel_dmc_fini()`, `intel_dmc_suspend()`, `intel_dmc_resume()`, and `intel_dmc_wait_fw_load()`.
- Firmware/program APIs: `intel_dmc_load_program()`, `intel_dmc_disable_program()`, `intel_dmc_has_payload()`, and `assert_main_dmc_loaded()`.
- Pipe APIs: `intel_dmc_enable_pipe()`, `intel_dmc_disable_pipe()`, `intel_pipedmc_irq_handler()`, `intel_pipedmc_start_mmioaddr()`, `intel_pipedmc_enable_event()`, and `intel_pipedmc_disable_event()`.
- Power/workaround APIs: `intel_dmc_block_pkgc()`, `intel_dmc_configure_dc_balance_event()`, `intel_dmc_start_pkgc_exit_at_start_of_undelayed_vblank()`, and `intel_dmc_update_dc6_allowed_count()`.
- Diagnostics APIs: `intel_dmc_debugfs_register()`, `intel_dmc_snapshot_capture()`, and `intel_dmc_snapshot_print()`.
- Forward declarations keep this header light: `enum pipe`, `enum pipedmc_event_id`, `struct intel_display`, `struct intel_crtc`, `struct intel_crtc_state`, `struct intel_dsb`, `struct intel_dmc_snapshot`, and `struct drm_printer`.

## Control Flow
The header itself has no executable control flow. It describes the intended lifecycle: initialize and asynchronously load firmware, wait or load the program before enabling deep power management, enable/disable pipe DMC around pipe state changes, service pipe DMC interrupts during operation, update debug/snapshot state for diagnostics, and clean up on suspend/fini.

## Dependencies
- Includes `<linux/types.h>` for `bool` and `u32`.
- Depends on display core types declared elsewhere rather than including their full definitions.
- Uses `enum pipedmc_event_id` from `intel_dmc_regs.h` by forward declaration, so callers that need event constants must include the register header too.

## Integration Points
- Included by display initialization, runtime power management, modeset, interrupt, flip queue, adaptive DCB, and debugfs code that needs DMC services.
- The public prototypes form the contract implemented in `intel_dmc.c`; mismatches will be caught at compile time.
- Snapshot functions integrate DMC state into larger display diagnostic capture/print paths.

## Risks
- There is a duplicate declaration of `intel_pipedmc_irq_handler()`, which is harmless for matching prototypes but can obscure header hygiene issues.
- The header exposes many operations that assume DMC firmware state is initialized or present; callers must respect platform support checks performed by the implementation.
- Event APIs accept raw `enum pipedmc_event_id` values, so callers must use event IDs valid for the target DMC and firmware.

## Test/Build Signals
- Compilation validates that all users see consistent prototypes and that implementation signatures match.
- Link errors would reveal missing implementation for any declared API used by other display objects.
- Runtime signals depend on the implementation: firmware load status, pipe DMC enable/disable behavior, interrupt handling, and debugfs/snapshot output.
