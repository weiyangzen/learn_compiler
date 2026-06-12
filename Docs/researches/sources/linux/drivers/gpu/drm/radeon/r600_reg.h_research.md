# Research: sources/linux/drivers/gpu/drm/radeon/r600_reg.h

## Purpose

`r600_reg.h` is a compact R600/R700 register-definition header. It names PCIe, RCU, UVD context, memory-controller aperture, RAM configuration, power-management, GPIO voltage, display swap, bus/config, ROM/SPLL, BIOS scratch, audio, and HDMI offset registers used by Radeon R600-family code.

## Important APIs/Data Structures

- PCIe and indirect blocks: `R600_PCIE_PORT_INDEX`, `R600_PCIE_PORT_DATA`, `R600_RCU_INDEX`, `R600_RCU_DATA`, `R600_UVD_CTX_INDEX`, and `R600_UVD_CTX_DATA`.
- Memory-controller aperture registers are split into R600 and R700 groups: FB location, AGP top/bottom/base, system aperture low/high/default, and associated masks/shifts.
- Display and memory format helpers include `R600_RAMCFG` channel-size bits and `R600_D1GRPH_SWAP_CONTROL` endian/crossbar field macros.
- Power and voltage control definitions include `R600_GENERAL_PWRMGT`, `R600_OPEN_DRAIN_PADS`, lower GPIO enable/control registers, ROM clock bits, SPLL function/status bits, and BIOS scratch registers.
- Bus/config definitions include `R600_BUS_CNTL`, `R600_BIOS_ROM_DIS`, `R600_CONFIG_*`, `R600_BIF_FB_EN`, `R600_FB_READ_EN`, `R600_FB_WRITE_EN`, `R600_CITF_CNTL`, and `R700_MC_CITF_CNTL`.
- Audio/HDMI definitions include audio PLLs, audio capability/status/verb registers, and DCE2/DCE3 HDMI instance offsets.

## Control Flow

This header has no executable control flow. It defines an include guard, a sequence of register offsets and bitfield macros, then closes the guard. Runtime control flow appears in source files that include these constants and use them with `RREG32()`, `WREG32()`, or packet-building macros.

## Dependencies

The header is self-contained and does not include other files. It assumes standard C preprocessor support and fixed-width integer use by including code. Consumers provide register read/write macros and hardware-family context.

## Integration Points

These definitions are consumed by Radeon R600-family initialization, memory-controller setup, display format setup, power management, BIOS scratch handling, and HDMI/audio code. `r600_hdmi.c` depends on the audio register names and HDMI instance offsets. DPM and low-level ASIC setup code use the power, GPIO, SPLL, and aperture definitions.

## Risks

Register constants must match hardware documentation or reverse-engineered behavior exactly. The audio block comment notes that those registers were reverse engineered and names may be wrong, so semantic assumptions in callers should be conservative. R600 and R700 memory-controller offsets differ; using the wrong family group can program the wrong register. Bitfield masks and shifts are used in read-modify-write sequences, so any typo can corrupt unrelated hardware fields.

## Test/Build Signals

Build signals include all consumers compiling without duplicate or missing register definitions. Runtime signals include correct VRAM/AGP aperture setup, display endian/crossbar programming, BIOS ROM access control, SPLL status polling, GPIO voltage control, and HDMI audio status reads. Hardware bring-up failures or invalid register readbacks around memory apertures, audio, or SPLL are likely signals to recheck these constants.
