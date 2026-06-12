# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_interrupts.c

## Purpose
`dpu_hw_interrupts.c` implements DPU core interrupt register mapping, masking, callback registration, dispatch, debugfs reporting, and IRQ preinstall/uninstall cleanup. It is the interrupt backend used by physical encoders and other DPU modules.

## Important APIs/Data Structures
The file defines per-generation `dpu_intr_reg` arrays for legacy, DPU 7.x+, and DPU 13.x+ register offsets. Public APIs include `dpu_hw_intr_init()`, `dpu_core_irq()`, `dpu_core_irq_read()`, `dpu_core_irq_register_callback()`, `dpu_core_irq_unregister_callback()`, `dpu_core_irq_preinstall()`, and `dpu_core_irq_uninstall()`. It uses `struct dpu_hw_intr` and `struct dpu_hw_intr_entry`.

## Control Flow
Initialization selects an interrupt register map from MDSS major version, sets the MDP base, builds an IRQ-register mask from top-level and catalog INTF/TE interrupts, and initializes the spinlock. The IRQ handler scans enabled register groups, reads status and enable masks, clears raw status, filters by enabled bits, maps each set bit to a DPU IRQ index, and invokes the registered callback. Registration stores the callback under lock and enables the bit; unregister disables and clears callback state.

## Dependencies
The file depends on DPU core IRQ declarations, KMS conversion, catalog INTF data, register I/O, tracepoints, debugfs, runtime PM in preinstall/uninstall, and Linux bit operations/spinlocks.

## Integration Points
Command, video, and writeback physical encoders register callbacks for vsync, pingpong done, CTL start, TE read pointer, underrun, and WB_DONE. `dpu_encoder_helper_wait_for_irq()` can pair waits with callback delivery or status reads. Debugfs exposes callback/count state when enabled.

## Risks
Only one callback is allowed per IRQ index; duplicate registration returns `-EBUSY`. Register map selection must match hardware generation or IRQs will be read/cleared at wrong offsets. The handler invokes callbacks while holding `irq_lock`, so callbacks must avoid operations that would deadlock on the same lock.

## Test/Build Signals
Build validates IRQ index macros and exported functions. Runtime signals include successful IRQ install, callbacks firing and counts increasing, no stale callbacks at uninstall, no invalid IRQ logs, and no vblank/WB_DONE/pingpong timeout symptoms.
