# Research: sources/linux/drivers/media/platform/rockchip/rkvdec/rkvdec-regs.h

## Purpose

This header describes the legacy RKVDEC register map used by RK3288/RK3328/RK3399-era hardware and the VP9 backend. It provides interrupt/status bit definitions, mode values, cache/QoS offsets, and packed C structures that mirror the common, H.26x, and VP9 register windows.

## Important APIs/Data Structures

- `RKVDEC_REG_INTERRUPT` and `RKVDEC_*` bit macros define enable, ready, error, timeout, and soft-reset state.
- `RKVDEC_MODE_HEVC`, `RKVDEC_MODE_H264`, and `RKVDEC_MODE_VP9` select the decoder mode.
- `struct rkvdec_common_regs` contains the shared control, stream, stride, and base-address registers.
- `struct rkvdec_h26x_regs` models H.264/HEVC reference, POC, RPS, scan-list, error, and COLMV registers.
- `struct rkvdec_vp9_regs` models VP9 probability/count, segmentation, reference scaling, stride, and motion-vector registers.
- `struct rkvdec_regs` overlays common registers with either H.26x or VP9 codec registers.

## Control Flow

Codec code fills an in-memory `struct rkvdec_regs`, then writes the packed structure to the MMIO region. The interrupt handler reads `RKVDEC_REG_INTERRUPT`, clears it with a zero write, and maps `RKVDEC_RDY_STA` to successful buffer completion while treating error or reset status as failed decode.

## Dependencies

The header depends on Linux bit macros and integer types. It is consumed by `rkvdec.c` for interrupts/QoS/watchdog handling and by `rkvdec-vp9.c` for VP9 register programming. Legacy H.264/HEVC files outside this work item also use the H.26x structures.

## Integration Points

The register structures are part of the ABI between the driver and Rockchip hardware. `rkvdec_memcpy_toio()` writes them, `variant->num_regs` limits how many words are copied for a given SoC, and cache-command offsets are touched immediately before starting VP9 decode.

## Risks

Packed bitfields are compiler- and layout-sensitive; any field reorder or width mistake writes incorrect hardware state. `variant->num_regs` must match the actual IP block because VP9 copies `MIN(sizeof(*regs), sizeof(u32) * num_regs)`. Status bits are reused for both enable and completion semantics, so interrupt writes must preserve the documented clear/start behavior.

## Test/Build Signals

Build signals are compile-time structure references from VP9 and core interrupt code. Runtime signals include successful VP9 decode, correct ready/error buffer states, no timeout watchdog completions, and no QoS/cache regressions on RK3328/RK3399-class hardware.
