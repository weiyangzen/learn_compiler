# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/sid.h

## Purpose
`sid.h` is a Southern Islands hardware constants header. It defines register offsets, bit masks, packet builders, DMA packet opcodes, display offsets, memory type encodings, PCIe indirect register indices, and UVD/VCE PLL fields used across SI AMDGPU modules.

## Important APIs/data structures
- Defines UVD UPLL and VCE PLL control registers and masks used by `si.c` media clock programming.
- Defines IH register offsets and bitfields used by `si_ih.c`.
- Defines PM4 `PACKET0`, `PACKET2`, `PACKET3`, and many PACKET3 opcodes used by SI GFX command emission.
- Defines SDMA register offsets, `SDMA_MAX_INSTANCE`, `DMA_PACKET`, `DMA_IB_PACKET`, `DMA_PTE_PDE_PACKET`, and DMA packet opcodes used by `si_dma.c`.
- Defines display CRTC, HPD, audio endpoint, cursor, graphics format, gamma, and color-space constants.
- Defines PCIe index/data registers, PIF PHY index/data registers, `PCIE_BUS_CLK`, and `TCLK`.

## Control flow
The header has no executable control flow. It is a compile-time vocabulary for MMIO programming and ring packet construction.

## Dependencies
The header is mostly self-contained but expects common bit manipulation macros such as `REG_SET` in contexts that use packet helpers. It complements generated register headers in `smu`, `gca`, `oss`, `gmc`, `dce`, and `bif`.

## Integration points
`si.c`, `si_dma.c`, and `si_ih.c` include this file directly. Its packet and register definitions are shared contracts between AMDGPU software and SI hardware engines.

## Risks
Because constants are raw hardware encodings, incorrect offsets or masks can cause MMIO writes to the wrong register or malformed command buffers. The header mixes many hardware domains, so unrelated-looking changes can affect display, DMA, media clocks, PCIe, or interrupt handling. Address high-bit fields in DMA helpers are limited by SI packet formats.

## Test/build signals
Compile success validates only symbol availability. Runtime validation is indirect: successful IH initialization, SDMA ring/IB tests, display bring-up, media clock programming, PCIe tuning, and absence of GPU hangs caused by malformed packets.
