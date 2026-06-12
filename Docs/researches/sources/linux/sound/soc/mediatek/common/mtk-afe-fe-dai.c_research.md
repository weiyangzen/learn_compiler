# Research: sources/linux/sound/soc/mediatek/common/mtk-afe-fe-dai.c

## Purpose

This file implements common MediaTek AFE front-end DAI operations and memory-interface helpers for startup, parameter programming, trigger control, IRQ allocation, suspend/resume backup, and register programming.

## Important APIs and Data Structures

- Exported DAI ops: `mtk_afe_fe_ops`.
- FE lifecycle helpers: `mtk_afe_fe_startup()`, `shutdown()`, `hw_params()`, `hw_free()`, `prepare()`, and `trigger()`.
- IRQ helpers: `mtk_dynamic_irq_acquire()` and `mtk_dynamic_irq_release()`.
- Memory-interface helpers set enable, address, channel, rate, format, and playback buffer size.
- It operates on `struct mtk_base_afe`, `mtk_base_afe_memif`, and `mtk_base_afe_irq`.

## Control Flow

Startup binds the substream to a memif, applies constraints, enables the agent, and dynamically allocates an IRQ if needed. `hw_params` requests DRAM resources, clears DMA memory, programs address/channel/rate/format. Trigger start enables the memif, configures IRQ counter and sample-rate code, then enables IRQ; stop disables memif, disables IRQ, and clears pending IRQ. Suspend backs up configured registers and calls platform runtime suspend; resume restores them.

## Dependencies

It depends on regmap, pm_runtime, ASoC runtime/DAI helpers, and SoC-provided callbacks in `mtk_base_afe` such as `memif_fs`, `irq_fs`, `runtime_suspend`, `runtime_resume`, and optional DRAM hooks.

## Integration Points

MediaTek SoC FE DAI drivers can use `mtk_afe_fe_ops` directly and call exported memif helpers from backend-specific code.

## Risks

Invalid register offsets are treated as no-ops, which can hide incomplete SoC data. Dynamic IRQ allocation uses `afe->irqs_size` as a sentinel. `mtk_memif_set_format()` logs unsupported formats but returns success, which may allow bad audio configuration.

## Test and Build Signals

Runtime signals include successful FE startup, allocated IRQ IDs, programmed memif base/end/current pointers, period IRQs, and register backup/restore across suspend/resume.
