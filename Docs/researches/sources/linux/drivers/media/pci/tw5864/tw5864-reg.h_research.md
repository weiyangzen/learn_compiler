# Research: sources/linux/drivers/media/pci/tw5864/tw5864-reg.h

## Purpose
`tw5864-reg.h` is the register map and bitfield catalog for the TW5864 hardware. It names direct MMIO registers, indirect-register addresses, interrupt bits, encoder controls, DMA buffer registers, video input status bits, motion-detection controls, and DDR/DSP setup fields.

## Important APIs/data structures
This header is macro-only. Important groups include H.264/DSP registers such as `TW5864_DSP`, `TW5864_VLC`, `TW5864_SLICE`, `TW5864_VLC_LENGTH`, and `TW5864_VLC_STREAM_BASE_ADDR`; interrupt controls such as `TW5864_INTR_STATUS_L/H`, `TW5864_INTR_ENABLE_L/H`, `TW5864_INTR_VLC_DONE`, and `TW5864_INTR_TIMER`; indirect video input macros such as `TW5864_INDIR_VIN_0(channel)` through `TW5864_INDIR_VIN_F(channel)`; and motion detection macros such as `TW5864_INDIR_MOTION_FLAG` and `TW5864_INDIR_MOTION_MASK`.

## Control flow
The header has no runtime control flow. It drives hardware behavior when used by direct MMIO helpers in `tw5864.h` and indirect helpers in `tw5864-util.c`.

## Dependencies
The macros use Linux bit helpers such as `BIT()` through including contexts. They are consumed by all TW5864 implementation files.

## Integration points
`tw5864-core.c` uses interrupt and PCI/DSP status registers. `tw5864-video.c` uses encoder, video geometry, input status, motion detection, and table-upload registers. `tw5864-util.c` uses indirect-control/data registers. The header is also included by `tw5864.h`, making the register map available wherever device state is visible.

## Risks
Register macros encode hardware knowledge and undocumented values; mistakes can cause silent hardware misconfiguration, DMA corruption, interrupt storms, or broken video format detection. Channel-indexed macros assume valid channel numbers. Several comments identify undeclared or reverse-engineered registers, so changes need hardware validation.

## Test/build signals
Compile-time signals are macro availability and no duplicate definitions. Runtime signals are indirect register access completing, interrupts firing and clearing, video input detection working, encoder DMA addresses honored, and H.264 output length/checksum behavior matching expectations.
