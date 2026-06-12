# Research: sources/linux/drivers/gpu/drm/meson/meson_registers.h

## Purpose

This header is the central Meson VPU/display register map for the DRM driver. It defines logical register offsets and bit fields for VPP, VIU/OSD, video decoders, VENC/ENCI/ENCP/ENCL, RDMA, gamma/LCD, AFBC decoders, blend blocks, HDMI routing, and arbiter/protection controls.

## Important APIs/Data Structures

- `_REG(reg)` converts logical register numbers to byte offsets by shifting left two bits.
- `writel_bits_relaxed(mask, val, addr)` is a convenience read-modify-write macro.
- Register groups include `VPP*`, `VIU*`, `VD1_IF0*`, `AFBC*`, `ENCI*`, `ENCP*`, `ENCL*`, `RDMA*`, `L_GAMMA*`, `VPU_*`, `OSD*_BLEND*`, and `VPU_MAFBC_*`.
- Bit-field macros define common control bits such as OSD enable, VPP blend sources, HDMI source routing, RDMA triggers, AFBC format bits, and VENC mode flags.

## Control Flow

The header is passive, but most in-scope files use it directly. Plane and overlay code populate cached VIU/VPP register values with these constants. Encoder code writes VENC and VPU HDMI routing registers. RDMA code programs channel 1 registers. AFBCD code programs both legacy OSD1 AFBCD and G12A MAFBC registers. The `_REG()` macro is applied at write sites to address MMIO registers through `priv->io_base`.

## Dependencies

It includes `<linux/io.h>` for relaxed MMIO helpers and expects `BIT()`/`GENMASK()` availability through kernel headers. It is hardware-register data, not an isolated library.

## Integration Points

This file is the shared contract between Meson DRM subsystems and VPU hardware. In this work item it is consumed by HDMI/DSI/CVBS encoders, HDMI/DSI bridge wrappers, primary and overlay planes, AFBC decoders, RDMA, and VCLK-related routing through other files.

## Risks

Because it is a large flat map, duplicate or overlapping defines can be difficult to audit; for example some offsets are reused for different hardware aliases. The `writel_bits_relaxed` macro performs an unlocked read-modify-write and should not be used where concurrent writers may touch the same register. Incorrect `_REG()` use would address the wrong byte offset. Many defines are SoC-specific but not namespaced by SoC.

## Test/Build Signals

Build signals include all consumers compiling with consistent macro names. Runtime validation is indirect: correct display output, plane blending, AFBC decode, RDMA replay, VENC timing, DSI panel output, HDMI routing, and absence of register-write faults across supported SoCs.
