# Research: sources/linux/sound/soc/amd/raven/chip_offset_byte.h

## Purpose

`chip_offset_byte.h` is the Raven ACP3.0 register offset catalog. It maps symbolic `mmACP_*` and related Audio AZ register names to absolute byte offsets used by the ACP3x PCI, PCM DMA, and I2S DAI code.

## Important APIs/Data Structures

- The header guard is `_acp_ip_OFFSET_HEADER`.
- ACP blocks covered include DMA, AXI2AXI ATU, clock/reset, miscellaneous interrupt/status, PGFSM/pin configuration, scratch registers, I2S/SP DMA and TDM registers, BT TDM registers, and Audio AZ registers.
- Register names used directly by the Raven drivers include `mmACP_PGFSM_STATUS`, `mmACP_SOFT_RESET`, `mmACP_EXTERNAL_INTR_*`, `mmACP_I2S_*`, `mmACP_BT_*`, `mmACP_I2STDM_*`, and `mmACP_BTTDM_*`.

## Control Flow

The file has no executable control flow. It is included through `acp3x.h`, and the driver code forms MMIO addresses by adding these absolute offsets to the mapped ACP base, then relying on `rv_readl()` / `rv_writel()` to subtract the physical base constant.

## Dependencies

It has no kernel API dependencies beyond preprocessing. It is depended on by the Raven shared header and all Raven source files that use register names from that header.

## Integration Points

This header is the register contract for ACP3x Raven support. It allows `pci-acp3x.c` to control power/reset/interrupts, `acp3x-pcm-dma.c` to program DMA windows and counters, and `acp3x-i2s.c` to program SP/BT TDM registers.

## Risks

Offsets are absolute hardware addresses, while mapped BAR access is relative. Any helper or caller that forgets the subtraction convention will access the wrong location. Register-name drift between this header and ACP3x hardware documentation would affect multiple drivers at once. Because it is a large flat macro file, compile success catches missing names but not wrong numeric offsets.

## Test/Build Signals

Build signals are successful preprocessing and no undefined `mmACP_*` macros in Raven sources. Runtime signals include ACP reset/power sequencing working, threshold interrupts appearing in the expected bits, and I2S/BT DMA counters advancing from the registers named here.
