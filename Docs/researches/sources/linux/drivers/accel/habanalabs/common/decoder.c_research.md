# Research: sources/linux/drivers/accel/habanalabs/common/decoder.c

## Purpose
This file provides the common decoder-side support for Habanalabs devices. It allocates per-decoder-core state, wires abnormal interrupt handling to a workqueue callback, maps decoder interrupt causes to notifier/reset behavior, and stops decoder engines during user-context teardown.

## Important APIs/data structures
- `struct hl_dec`: per-decoder-core structure holding `hdev`, `core_id`, `base_addr`, and the abnormal-interrupt work item.
- `hl_dec_init()`: allocates the per-core decoder array, initializes each core’s work item, and resolves each decoder MMIO base address through an ASIC callback.
- `hl_dec_fini()`: frees the decoder array.
- `dec_abnrm_intr_work()`: abnormal-interrupt worker that reads decoder status, logs the cause, clears the interrupt, chooses notifier/reset behavior, and may trigger a conditional device reset.
- `dec_print_abnrm_intr_source()`: helper that decodes individual VCMD status bits into a readable error string.
- `hl_dec_ctx_fini()`: per-context decoder shutdown helper that writes decoder control registers to stop enabled cores.

## Control flow
- Initialization starts in `hl_dec_init()`. If `asic_prop.max_dec` is zero, the file becomes a no-op. Otherwise it allocates `hdev->dec` as an array of `struct hl_dec`.
- For each decoder core, `hl_dec_init()` stores the owning device, initializes `abnrm_intr_work`, assigns the core index, and queries the core base address via `hdev->asic_funcs->get_dec_base_addr()`.
- If any decoder base address lookup fails, initialization aborts and unwinds through `hl_dec_fini()`, freeing the entire decoder array.
- Abnormal decoder interrupts are handled asynchronously in `dec_abnrm_intr_work()`. The worker reads `VCMD_IRQ_STATUS`, logs the raw status and decoded cause bits, writes the same value back to clear the interrupt, and reads again to flush the clear.
- The worker then derives behavior from status bits. Timeout sets `reset_required` and adds general hardware-error plus device-reset notification bits. Command-error sets undefined-opcode notification. End-command, bus-error, and abort set user-engine-error notification.
- If a reset is required, `dec_abnrm_intr_work()` calls `hl_device_cond_reset()` so the reset may be immediate or watchdog-delayed depending on broader device state. Otherwise it sends notifications through `hl_notifier_event_send_all()`.
- Context teardown calls `hl_dec_ctx_fini()`, which iterates enabled decoder cores according to `decoder_enabled_mask` and writes `0` to each `VCMD_CONTROL_OFFSET` register to stop the core.
- Final device teardown simply frees the decoder array with `hl_dec_fini()`.

## Dependencies
- Uses device-level reset and notifier services from `device.c`, specifically `hl_device_cond_reset()` and `hl_notifier_event_send_all()`.
- Is invoked from context teardown in `context.c` via `hl_dec_ctx_fini()`.
- Is initialized and finalized from device lifecycle code in `device.c` through `hl_dec_init()` and `hl_dec_fini()`.
- Relies on ASIC callbacks for decoder base-address discovery and on MMIO access macros `RREG32`/`WREG32`.

## Integration points
- Device init/fini: the decoder subsystem is brought up after CB pool initialization and released during device fini.
- User-context teardown: decoder cores are explicitly stopped before user ASID/VM resources are released.
- Event handling: decoder abnormal interrupts feed into the same notifier/reset infrastructure used by other hardware fault paths.

## Risks
- The file assumes decoder register access remains valid when the abnormal-interrupt worker runs. If device reset/teardown races are mishandled elsewhere, this worker could touch stale MMIO state.
- `hl_dec_ctx_fini()` stops all enabled decoder cores for the context teardown callsite, but it does not appear to track per-context decoder ownership locally. Its safety depends on higher-level assumptions about active compute-context exclusivity.
- Timeout interrupts escalate to conditional reset, so incorrect status-bit interpretation here would have large blast radius.

## Test/build signals
- Runtime logs are explicit: abnormal interrupt status, decoded sources, invalid decoder base addresses, and any follow-on reset/notifier behavior should be visible during fault injection.
- Functional testing should cover at least one non-timeout abnormal interrupt path and one timeout path to confirm the distinction between notifier-only handling and reset escalation.
- Build-time coupling is small and clear; interface changes to `struct hl_dec`, device properties, or ASIC decoder callbacks would surface quickly during compilation.
