# Research: sources/linux/drivers/gpu/drm/bridge/synopsys/dw-hdmi.h

## Purpose

`dw-hdmi.h` is the local hardware register map for the DesignWare HDMI transmitter core used by `dw-hdmi.c`. It defines register offsets and bit-field constants for identification, interrupts, video sample/packetizer/frame-composer blocks, PHY and PHY-I2C control, audio paths, HDCP-related configuration, color-space conversion, main-controller clocks/resets, internal I2C/DDC, and HDMI 3D TX PHY registers.

## Important APIs/data structures

This header does not define callable functions or C structs. Its important surface is macro and enum data:

- `HDMI_*` register offset macros identify MMIO/regmap addresses used by the core driver.
- Field-value constants inside the large enum describe bit masks and encoded values for registers such as `HDMI_MC_CLKDIS`, `HDMI_CSC_CFG`, `HDMI_AUD_CONF*`, `HDMI_AHB_DMA_*`, `HDMI_A_HDCPCFG*`, `HDMI_I2CM_*`, and PHY I2C controls.
- Product and configuration register constants let `dw-hdmi.c` validate controller identity and detect hardware features such as audio and CEC capability.
- `HDMI_3D_TX_PHY_*` register and bit definitions support the internal Synopsys HDMI 3D TX PHY programming path.

## Control flow

There is no executable control flow in this file. Its definitions are consumed by `dw-hdmi.c` in several runtime flows:

- Probe reads identification/configuration registers and selects PHY/audio/CEC behavior.
- Interrupt handlers read/mask/ack `HDMI_IH_*` and PHY status registers.
- Video setup writes frame composer, packetizer, sample, CSC, and infoframe registers.
- Audio setup writes clock-regenerator, I2S, GP, AHB DMA, and frame-composer audio registers.
- Internal DDC uses the `HDMI_I2CM_*` and interrupt constants.
- PHY setup and I2C access use `HDMI_PHY_*`, `HDMI_PHY_I2CM_*`, and 3D TX PHY constants.

## Dependencies

The header is self-contained aside from standard preprocessor expectations and `BIT()` usage where included after Linux bit helpers are already available through the C file include stack. It is private to the Synopsys HDMI bridge implementation and is included directly by `dw-hdmi.c`.

## Integration points

Its primary integration point is the regmap access layer in `dw-hdmi.c`: offsets are shifted by `hdmi->reg_shift` to support 8-bit or 32-bit register spacing. The definitions also indirectly integrate with platform PHY callbacks because those callbacks use core helpers that write registers named here.

The register constants are also part of the implicit contract with child audio and CEC support: `dw-hdmi.c` passes read/write callbacks to child devices, and those callbacks operate against this register map.

## Risks

- Register offsets and bit encodings are hardware contracts; any incorrect constant can cause silent hardware misconfiguration.
- The file mixes offsets, masks, shifts, and encoded values. Misusing a value constant as a mask, or the reverse, can produce subtle failures.
- Some comments note hardware-specific behavior, such as unavailable manual CTS bits; code using these constants must preserve those distinctions.
- Because the header is local and broad, new core-driver features can accidentally depend on constants without documenting the relevant hardware revision constraints.

## Test/build signals

Build coverage is indirect: successful compilation of `dw-hdmi.c` validates macro names and basic type usage. Runtime validation comes from probe ID checks, successful PHY/audio/CEC initialization, working EDID reads, correct HPD interrupt behavior, and stable video/audio output across HDMI modes.
