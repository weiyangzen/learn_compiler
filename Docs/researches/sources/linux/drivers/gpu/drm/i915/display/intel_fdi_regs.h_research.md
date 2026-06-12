# Research: sources/linux/drivers/gpu/drm/i915/display/intel_fdi_regs.h

## Purpose
Defines FDI MMIO register addresses and bit fields for PLL BIOS registers, FDI TX/RX control, link training, RX misc/TU size, RX interrupt status/mask, and PLL control.

## Important APIs/Data Structures
- Register macros include `FDI_PLL_BIOS_*`, `FDI_PLL_FREQ_CTL`, `FDI_RX_CHICKEN()`, `FDI_TX_CTL()`, `FDI_RX_CTL()`, `FDI_RX_MISC()`, `FDI_RX_TUSIZE*()`, `FDI_RX_IIR()`, `FDI_RX_IMR()`, and `FDI_PLL_CTL_*`.
- Bit fields cover TX/RX enable, PLL enable, link training patterns for ILK/SNB/IVB/CPT, voltage/emphasis presets, lane width, enhanced frame enable, composite sync, auto training, BPC selection, PCD clock, RX powerdown lanes, and lock/error interrupt bits.

## Control Flow
No runtime control flow. The macro definitions are consumed by FDI training code to move hardware through pattern 1, pattern 2, normal/idle training, PLL enable/disable, and interrupt lock checks.

## Dependencies
Includes `intel_display_reg_defs.h` for `_MMIO` and `_MMIO_PIPE`.

## Integration Points
Used by `intel_fdi.c` and any display code asserting or programming FDI state. It also shares generic display register dependencies such as pipe selection.

## Risks
Several generations place equivalent concepts in different bit ranges. Mixing IVB, CPT, and legacy pattern masks can break training. Hardcoded voltage/emphasis constants are stepping/platform-sensitive.

## Test/Build Signals
Build catches macro syntax issues; runtime validation requires actual FDI hardware paths, training lock bits in `FDI_RX_IIR`, absence of training failure logs, and correct PLL/TX/RX state assertions.
