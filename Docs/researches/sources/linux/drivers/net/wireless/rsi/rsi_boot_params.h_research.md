# Research: sources/linux/drivers/net/wireless/rsi/rsi_boot_params.h

## Purpose
`rsi_boot_params.h` defines the packed boot-parameter wire formats and clock/PLL constants used by management firmware commands during RSI 91x startup. It is a hardware contract between the host driver and firmware boot logic for 9113 and 9116 variants.

## Important APIs/data structures
- Bitmap constants such as `CRYSTAL_GOOD_TIME`, `BOOTUP_MODE_INFO`, `WIFI_TAPLL_CONFIGS`, `WIFI_PLL960_CONFIGS`, `WIFI_AFEPLL_CONFIGS`, and `WIFI_SWITCH_CLK_CONFIGS` select which boot parameter sections are valid.
- 20 MHz and 40 MHz PLL constants define TA PLL and PLL960 M/N/P values plus UMAC clock selections.
- `struct tapll_info`, `struct pll960_info`, `struct afepll_info`, `struct pll_config`, and `struct pll_config_9116` describe PLL register payloads.
- `struct switch_clk` and `struct switch_clk_9116` describe clock switch payloads and flags such as `RSI_SWITCH_TASS_CLK`, `RSI_SWITCH_QSPI_CLK`, and `RSI_MODEM_CLK_160MHZ`.
- `struct device_clk_info` and `struct device_clk_info_9116` group clock-related sections.
- `struct bootup_params` and `struct bootup_params_9116` are the payloads sent in boot parameter management frames.
- Tokens `LOADED_TOKEN` and `ROM_TOKEN` tell firmware whether host-supplied boot params or ROM defaults should be used.
- Mode flags include `BT_COEXIST`, `BOOTUP_MODE`, and the `CUR_DEV_MODE_9116` extraction macro.

## Control flow
This header has no executable control flow. It is consumed by `rsi_91x_mgmt.c`, which instantiates 20 MHz and 40 MHz boot parameter templates, chooses the correct one based on device and channel-width needs, fills a management frame, and sends `BOOTUP_PARAMS_REQUEST` during firmware initialization. For 9116 hardware the driver uses the 9116-specific structure with a different PLL/switch-clock layout and boot mode fields.

## Dependencies
- Kernel fixed-width and endian types such as `__le16` and `__le32`.
- `BIT()` macro for flag construction.
- Management code that wraps these payloads in RSI command descriptors.

## Integration points
- Directly included by management code through `rsi_mgmt.h` or related local headers.
- Its structures are embedded inside firmware command structures sent by `rsi_load_bootup_params()` and `rsi_load_9116_bootup_params()`.
- The values interact with HAL reset/firmware-loading behavior because clock and boot mode choices determine how firmware starts and which radios/coexistence modes are enabled.

## Risks
- Structure layout and endian annotations are part of the firmware ABI; padding or field-order changes can break boot.
- PLL and clock constants are hardware-specific; reusing 9113 values for 9116 or vice versa can prevent MAC/BB/RF initialization.
- `CUR_DEV_MODE_9116` references a symbol-like `bootup_params_9116` expression and is sensitive to scope if reused outside the expected context.
- Boot tokens control whether firmware trusts host parameters; incorrect token use can silently select ROM defaults.

## Test/build signals
- Build signal: all structures compile with the management frame builders and no padding-sensitive warnings in packed contexts.
- Runtime success signals: boot parameter request is accepted, firmware proceeds to EEPROM/reset/radio capability confirmations, and MAC init completes.
- Failure signals: firmware stalls after boot params, card-ready repeats, PLL/radio programming confirmations never arrive, or 9116-specific boot mode is decoded incorrectly.
