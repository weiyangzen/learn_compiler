# Research: sources/linux/drivers/media/platform/verisilicon/rockchip_vpu981_regs.h

## Purpose
This header defines the RK3588 VPU981 AV1 decoder and postprocessor register map for Hantro. It provides `struct hantro_reg` constants for bitfield writes plus raw offsets for interrupts, configuration, and DMA address registers.

## Important APIs/Data Structures
- `AV1_SWREG(nr)` converts AV1 software register numbers to byte offsets.
- `AV1_DEC_REG(b, s, m)` constructs a `const struct hantro_reg` with base, shift, and mask fields.
- `av1_*` constants describe decode enable, codec mode, dimensions, references, segmentation, loop filters, CDF/probability, film grain, CDEF, loop restoration, superres, motion-vector offsets, stream parameters, and postprocessor controls.
- `AV1_*` address macros identify DMA-backed input, output, reference, tile, CDEF, loop-restoration, film-grain, and probability-table registers.
- `AV1_REG_INTERRUPT`, `AV1_REG_INTERRUPT_DEC_RDY_INT`, `AV1_REG_CONFIG`, and `AV1_REG_CONFIG_DEC_CLK_GATE_E` support IRQ/reset-style handling.

## Control Flow
There is no runtime control flow in this header. It is consumed by AV1 decode and IRQ code, which pass the `struct hantro_reg` constants to `hantro_reg_write()` or address constants to `hantro_write_addr()`.

## Dependencies
The header includes `hantro.h` for `struct hantro_reg` and assumes kernel bit macros are available. It does not include V4L2 AV1 controls directly; those are handled by the decoder source.

## Integration Points
`rockchip_vpu981_hw_av1_dec.c` uses this header for nearly all AV1 register programming and postprocessor setup. `rockchip_vpu_hw.c` uses the interrupt and config constants in the RK3588 VPU981 IRQ handler.

## Risks
Any incorrect bitfield descriptor can misprogram AV1 decode without compiler errors. The header has many adjacent AV1 fields packed into the same software registers, so overlapping masks or wrong shifts can affect unrelated features. Because constants are exposed as compound literals through macros, users should treat them as register descriptors, not mutable data.

## Test/Build Signals
Build signals are successful compilation of VPU981 AV1 and Rockchip IRQ code. Runtime signals are indirect: AV1 decoding, post-processing, interrupt handling, and DMA address programming should work across 8/10-bit, tiled, film-grain, CDEF, loop-restoration, and superres cases.
