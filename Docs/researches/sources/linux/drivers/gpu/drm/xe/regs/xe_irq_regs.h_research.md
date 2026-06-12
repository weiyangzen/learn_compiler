# Research: sources/linux/drivers/gpu/drm/xe/regs/xe_irq_regs.h

## Purpose
This header defines master interrupt, per-engine interrupt, interrupt identity, enable, and mask registers for Xe GT, display, SoC, I2C, GuC, GSC, media, and reserved interrupt sources.

## Important APIs/Data Structures
It exports `DG1_MSTR_TILE_INTR`, `GFX_MSTR_IRQ`, `GT_INTR_DW(x)`, enable registers such as `RENDER_COPY_INTR_ENABLE`, identity register `INTR_IDENTITY_REG(x)`, selector `IIR_REG_SELECTOR(x)`, and many mask registers. Bit helpers extract interrupt class, instance, and payload via `INTR_ENGINE_CLASS(x)`, `INTR_ENGINE_INSTANCE(x)`, and `INTR_ENGINE_INTR(x)`.

## Control Flow
There is no executable code. Hardware interrupt paths read and write these registers to enable sources, mask sources, decode interrupt identity, and clear or route events.

## Dependencies
It includes `regs/xe_reg_defs.h` for `XE_REG`, `XE_REG_OPTION_VF`, `REG_BIT`, `REG_GENMASK`, and field extraction helpers.

## Integration Points
The definitions are consumed by Xe IRQ setup, GT interrupt dispatch, GuC/GSC interrupt handling, SR-IOV VF interrupt access, and engine-specific interrupt masking.

## Risks
Some registers are tagged `XE_REG_OPTION_VF` while comments note VF access changes after version 12.50; users must still gate runtime behavior by platform capability. Incorrect bit routing can mask critical interrupts or expose non-VF-safe access.

## Test/Build Signals
Build coverage comes through IRQ implementation. Runtime signals include engine interrupts, GuC/GSC interrupts, display/SOC/I2C interrupt delivery, and SR-IOV VF interrupt behavior.
