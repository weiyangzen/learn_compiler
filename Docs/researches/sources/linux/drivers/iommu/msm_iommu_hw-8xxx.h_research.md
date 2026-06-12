# Research: sources/linux/drivers/iommu/msm_iommu_hw-8xxx.h

## Purpose

This header is the low-level register and bitfield map for Qualcomm MSM 8xxx IOMMU hardware. It provides raw MMIO access helpers, named register offsets, field masks, field shifts, and convenience macros used by `msm_iommu.c` to reset hardware, program context banks, route MIDs, invalidate TLBs, and inspect faults.

## Important APIs/Data Structures

- `GET_GLOBAL_REG()`, `GET_CTX_REG()`, `SET_GLOBAL_REG()`, and `SET_CTX_REG()` perform raw global and context-bank MMIO using `CTX_SHIFT`.
- Numbered and field helpers include `SET_GLOBAL_REG_N()`, `GET_GLOBAL_REG_N()`, `GET_GLOBAL_FIELD()`, `GET_CONTEXT_FIELD()`, `SET_GLOBAL_FIELD()`, `SET_CONTEXT_FIELD()`, `GET_FIELD()`, and `SET_FIELD()`.
- Page-table constants define first-level and second-level descriptor shapes, including table/section types, large/small page types, AP bits, TEX/cache/shareability bits, offsets, and non-global bits.
- Register groups cover global routing/control/fault registers such as `M2VCBR_N`, `CBACR_N`, `GLOBAL_TLBIALL`, `CR`, `ESR`, `ESYNR0`, `ESYNR1`, `REV`, and `IDR`.
- Context register groups cover `SCTLR`, `ACTLR`, `CONTEXTIDR`, `TTBR0`, `TTBR1`, `TTBCR`, `PAR`, `FSR`, `FAR`, `FSYNR0`, `FSYNR1`, `PRRR`, `NMRR`, context TLB invalidation registers, V2P registers, and `RESUME`.

## Control Flow

The header has no functions beyond macro expansion, but its macro pattern is the effective control surface for hardware access. Setter macros read-modify-write fields or write full registers; getter macros read full registers or extract fields. `msm_iommu.c` sequences these macros during reset, context programming, TLB invalidation, and fault dumping.

## Dependencies

The macros require `readl()` and `writel()` MMIO helpers from Linux I/O headers. They assume ARM short-descriptor page-table terminology and MSM 8xxx register layout. Consumers must pass valid mapped MMIO bases and context indexes.

## Integration Points

The MSM driver uses this file for all hardware-specific programming. Context setup uses TTBR/TCR/PRRR/NMRR and control fields; MID routing uses `M2VCBR_N` and `CBACR_N`; TLB maintenance uses `CTX_TLBIALL`, `TLBIVA`, and global invalidation registers; fault handling reads `FSR`, `FAR`, `FSYNR0`, `FSYNR1`, and related fields.

## Risks

These macros do not validate addresses, context indexes, masks, or shifts. `SET_FIELD()` uses read-modify-write without locking by itself, so callers must serialize shared register access. The header is large and repetitive, making duplicate or inconsistent field definitions possible. Any register-layout mismatch with a non-8xxx variant would directly corrupt hardware programming.

## Test/Build Signals

Build signals are macro expansion correctness in `msm_iommu.c`. Runtime validation includes successful reset, valid PAR sanity check, correct context-bank programming, functioning TLB invalidation, and accurate fault register dumps. Sparse or compiler warnings around pointer arithmetic and macro arguments are also useful signals.
