# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_regs.h

## Purpose
`intel_display_regs.h` is the central display MMIO register catalog for the i915 display driver. It maps display hardware blocks to `i915_reg_t` register macros and bit definitions used by the display code to program clocks, pipes, planes, scalers, interrupts, hotplug, PCH transcoders, workarounds, and platform-specific display control registers.

## Important APIs/data structures
This header is macro-heavy rather than type-heavy. Important API families include `_MMIO`, `_MMIO_PIPE`, `_MMIO_PORT`, `_MMIO_TRANS`, `_PICK`, and register-family helpers such as `GEN7_PIPE_DE_LOAD_SL(pipe)`, `BXT_PHY_CTL(port)`, `DPLL(dev_priv, pipe)`, `FP0(pipe)`, `PIPE_CHICKEN(pipe)`, `CHICKEN_TRANS(display, trans)`, `GEN8_DE_PIPE_IRQ_REGS(pipe)`, and `PCH_TRANS_*`.

The data model is the display hardware register layout itself. Macros describe:
- Display PLL and clock registers: `DPLL`, `DPLL_MD`, `FP0`, `FP1`, raw clock and CDCLK-related definitions.
- PHY and lane control: DPIO, BXT PHY, `DISPLAY_PHY_CONTROL`, `DISPLAY_PHY_STATUS`.
- Interrupt and error registers: `DERRMR`, `GEN7_ERR_INT`, `GEN8_DE_*`, `GEN11_DE_HPD_*`, `SDE*`, PICA interrupt registers.
- Pipe, scaler, watermark, and plane-related registers, including SKL panel scaler windows and coefficients.
- Workaround/chicken registers such as `GEN8_CHICKEN_DCPR_1`, `GEN9_CLKGATE_DIS_*`, `CHICKEN_TRANS`, and display capability/fuse registers.
- PCH transcoder and infoframe registers for split CPU/PCH display pipelines.

## Control flow
The header has no runtime control flow. Its conditional behavior is encoded through macro selection, especially pipe/port/transcoder index helpers and generation-aware helpers such as `CHICKEN_TRANS(display, trans)`. Call sites in C files evaluate platform predicates and pass pipe, port, transcoder, or PLL identifiers into these macros before calling low-level MMIO helpers.

## Dependencies
The file depends on the i915 display register abstraction and shared enum space supplied by surrounding i915 headers, including pipe, port, transcoder, HPD pin, display version, and MMIO helper definitions. Register values are consumed through lower-level helpers such as `intel_de_read()`, `intel_de_write()`, and `intel_de_rmw()` in implementation files.

## Integration points
This header is included by display interrupt handling, clocking, watermark, plane, scaler, hotplug, PHY, workaround, and reset paths. In this work item, it is directly used by `intel_display_wa.c` for chicken/clock-gating workaround bits and by `intel_display_rps.c` for `DE_PCU_EVENT`.

## Risks
Register macros are a high-blast-radius surface: incorrect offsets or bit masks can program unrelated hardware state. Per-platform variants are easy to confuse because many blocks have similar names but different base addresses or bit positions. Macro families that compute offsets from enum values rely on enum ordering remaining compatible with hardware layout. There is little type checking beyond `i915_reg_t`, so review must verify both the selected register and the selected bit.

## Test/build signals
Build coverage comes from every C file that includes the header; undefined macros or incompatible enum usage fail at compile time. Runtime signals are hardware dependent: display bring-up failures, interrupt storms, hotplug failures, FIFO underruns, bad watermarks, or failed modesets can indicate incorrect definitions. Register changes should be validated across affected display generations because unused macros on one platform may be active on another.
