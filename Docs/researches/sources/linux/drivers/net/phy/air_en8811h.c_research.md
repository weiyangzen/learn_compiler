# Research: sources/linux/drivers/net/phy/air_en8811h.c

## Purpose

This file implements Airoha EN8811H and AN8811HB 2.5G PHY drivers. It loads external MD32 firmware, accesses internal PBUS registers through paged MDIO, configures SerDes polarity, exposes LED hardware control, registers an optional clock output provider, and supplies phylib link management.

## Important APIs/Data Structures

- `en8811h_driver[]` registers entries for `EN8811H_PHY_ID` and `AN8811HB_PHY_ID`.
- `struct en8811h_priv` stores firmware version, MCU restart state, LED rules/state, clock hardware, the owning `phy_device`, and saved CKO state.
- PBUS helpers include `air_buckpbus_reg_read`, `air_buckpbus_reg_write`, `air_buckpbus_reg_modify`, and `air_write_buf`.
- LED callbacks include `air_led_blink_set`, `air_led_brightness_set`, `air_led_hw_control_set`, `air_led_hw_control_get`, and `en8811h_led_hw_is_supported`.
- Clock callbacks are split between EN8811H and AN8811HB implementations.

## Control Flow

Probe allocates private data, loads DM and DSP firmware, marks Clause 45 MMDs present, installs default LED rules, sets up CKO as a clock provider when common clock support is enabled, and configures LED GPIOs as outputs. `config_init()` restarts the MCU after later resets, programs mode and SerDes polarity, and enables user-defined LED mode. Autonegotiation rejects forced mode, advertises 2.5G through 10GBASE-T AN registers, and delegates restart to `__genphy_config_aneg()`. Status reads generic link/LPA data plus vendor 2.5G partner ability and hardware speed.

## Dependencies

The driver depends on phylib, firmware loading, unaligned data helpers, firmware-node properties, `phy-common-props` polarity parsing, optional `CONFIG_COMMON_CLK`, and LED trigger definitions.

## Integration Points

Firmware files are declared with `MODULE_FIRMWARE`. Device properties influence polarity and clock naming. The driver integrates with phylib LED APIs, clock provider registration, ethtool link settings, and interrupt handling through MCU command registers.

## Risks

Firmware load is mandatory for probe and uses multiple binary names. PBUS access depends on page selection and restoration, so missing restore paths would corrupt later MDIO operations. Older firmware lacks the 2.5G partner-ability register, forcing an inference from negotiated speed. `config_intr` only clears interrupts, while the handler always triggers the state machine after a successful clear.

## Test/Build Signals

Build signal is `CONFIG_AIR_EN8811H_PHY` producing `air_en8811h.o` and requiring `PHY_COMMON_PROPS`. Runtime signals include firmware version logging, CKO registration when enabled, LED trigger programming, correct full-duplex 10/100/1000/2500 status, and suspend/resume preserving clock context.
