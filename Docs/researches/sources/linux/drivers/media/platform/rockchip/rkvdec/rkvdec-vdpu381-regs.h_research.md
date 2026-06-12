# Research: sources/linux/drivers/media/platform/rockchip/rkvdec/rkvdec-vdpu381-regs.h

## Purpose

This header defines the VDPU381 H.264/HEVC register map used by the RK3588-class RKVDEC backend. It separates common control registers, common address registers, codec parameter registers, codec address registers, and high POC registers with offsets matching the hardware MMIO layout.

## Important APIs/Data Structures

- `OFFSET_COMMON_REGS`, `OFFSET_CODEC_PARAMS_REGS`, `OFFSET_COMMON_ADDR_REGS`, `OFFSET_CODEC_ADDR_REGS`, and `OFFSET_POC_HIGHBIT_REGS` define write windows.
- `VDPU381_MODE_*`, timeout constants, decode-enable offsets, and interrupt status bits are used by run and IRQ paths.
- `struct rkvdec_vdpu381_regs_common` contains mode, enable, stream length, stride, gating, and timeout fields.
- `struct rkvdec_vdpu381_regs_common_addr` contains stream/output/COLMV/error/RCB base addresses.
- H.264 and HEVC parameter/address/high-POC structures are combined into `struct rkvdec_vdpu381_regs_h264` and `struct rkvdec_vdpu381_regs_hevc`.

## Control Flow

Codec backends fill these structures in memory, then copy each register group to its corresponding offset with `rkvdec_memcpy_toio()`. The common driver reads `VDPU381_REG_STA_INT` on interrupt, clears it, treats `VDPU381_STA_INT_DEC_RDY_STA` as success, and restores IOMMU state on reset, timeout, or error bits.

## Dependencies

The header depends only on Linux types and bit macros. It is consumed by VDPU381 H.264/HEVC backends and by `rkvdec.c` for interrupt handling and decode start state.

## Integration Points

This register layout is coupled to `rkvdec_vdpu381_h264.c`, `rkvdec_vdpu381_hevc.c`, the variant ops table, and the RCB allocator because `common_addr.rcb_base` has a fixed array size used by variant RCB size tables.

## Risks

Bitfield definitions directly encode undocumented hardware contracts; wrong reserved widths or packed layout will silently corrupt register writes. Timeout constants are reused for software watchdog scheduling, so hardware and software timeout units must stay consistent. The include guard name overlaps the generic RKVDEC naming style, making accidental guard collisions a maintenance risk.

## Test/Build Signals

Compile-time use by both VDPU381 codecs is the first signal. Hardware validation should show correct mode selection for H.264 and HEVC, valid RCB addressing, ready interrupts through `VDPU381_STA_INT_DEC_RDY_STA`, and no unexpected soft-reset or timeout bits.
