# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_core_irq.h

## Purpose

This header declares the public core IRQ interface for the DPU KMS layer. It abstracts installation, dispatch, register readback, callback registration, callback removal, and debugfs exposure for DPU hardware interrupts.

## Important APIs/Data Structures

- `dpu_core_irq_preinstall(struct msm_kms *kms)` prepares IRQ state before DRM IRQ installation.
- `dpu_core_irq_uninstall(struct msm_kms *kms)` tears down IRQ state.
- `dpu_core_irq(struct msm_kms *kms)` is the top-level IRQ handler entry returning `irqreturn_t`.
- `dpu_core_irq_read(struct dpu_kms *dpu_kms, unsigned int irq_idx)` reads status for a logical DPU IRQ index.
- `dpu_core_irq_register_callback(...)` and `dpu_core_irq_unregister_callback(...)` manage per-IRQ callbacks.
- `dpu_debugfs_core_irq_init(...)` exposes IRQ state under debugfs when implemented.

## Control Flow

The header itself contains no control flow. Its API implies a lifecycle: preinstall during KMS IRQ setup, `dpu_core_irq` on interrupt delivery, callback registration by subsystems that need vblank/underrun/PP_DONE/writeback events, callback removal during shutdown or resource disable, and uninstall during teardown.

## Dependencies

It includes `dpu_kms.h` for `struct dpu_kms` and `struct msm_kms`, and `dpu_hw_interrupts.h` for DPU IRQ index/register helpers and interrupt hardware definitions. It also depends on kernel IRQ types and debugfs `struct dentry` availability through included headers.

## Integration Points

Encoder physical implementations use callback registration to wait for hardware events, and `dpu_encoder_helper_wait_for_irq()` calls `dpu_core_irq_read()` to detect late IRQ status after timeout. Catalog files supply `DPU_IRQ_IDX(...)` values consumed by hardware blocks, and the IRQ layer maps those indices to callbacks. KMS initialization owns the preinstall/uninstall lifecycle.

## Risks

Callback registration must be balanced with unregistration or stale callback pointers can be invoked from IRQ context. Logical IRQ indices must match catalog definitions, or callbacks fire for the wrong hardware event. `dpu_core_irq_read()` is used in timeout recovery paths, so incorrect readback can convert a real timeout into a false success or vice versa.

## Test/Build Signals

Build signals are successful compilation of DPU IRQ users against these prototypes. Runtime signals include vblank callbacks, PP_DONE/frame-done callbacks, underrun reporting, writeback completion, successful IRQ timeout recovery paths, and debugfs IRQ state creation under the DPU debug tree.
