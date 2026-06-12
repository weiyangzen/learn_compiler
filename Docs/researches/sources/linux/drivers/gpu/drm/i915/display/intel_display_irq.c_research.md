# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_irq.c

## Purpose
This file implements display interrupt reset, mask update, postinstall, handler, vblank, PIPestat, hotplug-side dispatch, pipe fault reporting, PSR/DSB/PM demand handling, and IRQ snapshot support across legacy i9xx, Ironlake, Valleyview/Cherryview, Broadwell/Gen8, Gen11+, DG1, and newer Xe display interrupt layouts.

## Important APIs/Data Structures
- Generic helpers: `irq_reset()`, `irq_init()`, `error_reset()`, `error_init()`, `assert_iir_is_zero()`.
- Mask update APIs: `ilk_update_display_irq()`, `bdw_update_port_irq()`, `bdw_enable_pipe_irq()`, `bdw_disable_pipe_irq()`, `ibx_display_interrupt_update()`, and PIPestat enable/disable helpers.
- Handler APIs: `ilk_display_irq_handler()`, `gen8_de_irq_handler()`, `gen11_display_irq_handler()`, `gen11_gu_misc_irq_ack()`, `gen11_gu_misc_irq_handler()`, and legacy PIPestat handlers.
- Reset/postinstall APIs: `i9xx_display_irq_reset()`, `ilk_display_irq_reset()`, `vlv_display_irq_reset()`, `gen8_display_irq_reset()`, `gen11_display_irq_reset()`, `i915/i965/vlv/ilk/gen8/gen11/dg1_*postinstall()`.
- Vblank APIs: `i8xx/i915gm/i965/ilk/bdw_enable_vblank()` and matching disable functions.
- Fault data: `struct pipe_fault_handler` tables and `struct intel_display_irq_snapshot`.

## Control Flow
IRQ setup resets interrupt and error registers, initializes cached IMR masks, then postinstall functions unmask generation-specific display, PCH/SDE, port, pipe, misc, HPD, AUX, and error sources. Runtime mask update helpers require `display->irq.lock` and parent IRQ enablement. Handlers read and acknowledge IIR/status registers, dispatch to vblank, flip-done, pipe CRC, FIFO underrun, GMBUS, AUX, hotplug, PCH, PSR, DSB, PM demand, DSI TE, and pipe fault handlers, then warn on unreported faults. Vblank enable/disable selects generation-specific mechanisms and may schedule PSR vblank notification work.

## Dependencies
- DRM print and vblank helpers plus GMD interrupt register definitions.
- i915 display register, RPM, RPS, trace, type, DMC, DP AUX, DSB, FDI, FIFO underrun, GMBUS, HPD IRQ, parent IRQ, pipe CRC, plane, PM demand, PSR, and DSI register headers.

## Integration Points
- `intel_display_irq_init()` is called during early display probe and initializes `display->irq.lock`, immediate vblank disable, HPD IRQ support, and vblank notify work.
- Top-level interrupt code calls the exported generation-specific handlers and postinstall/reset functions.
- Vblank hooks integrate with DRM CRTC vblank infrastructure and CRTC state.
- Fault handlers call plane `capture_error` hooks and FIFO underrun/PSR/PM demand/GMBUS/AUX/HPD subsystems.

## Risks
- Interrupt mask caches must stay synchronized with hardware registers under `display->irq.lock`; races can lose interrupts or leave spurious sources enabled.
- Generation-specific register layouts and power wells require careful gating before register access.
- Handler order matters for edge-triggered status bits and PIPestat ack/re-enable sequences.
- The subset source shows duplicate statements in a few places, making compile and review validation essential.

## Test/Build Signals
- Compile coverage validates register macros, handler tables, and exported function declarations.
- Runtime signals include vblank counter operation, page-flip completion events, hotplug/AUX/GMBUS interrupts, FIFO underrun reporting, pipe CRC capture under debugfs, suspend/resume IRQ reset, and no lockdep warnings.
- IRQ snapshot capture/print provides diagnostic output for error-state collection.
