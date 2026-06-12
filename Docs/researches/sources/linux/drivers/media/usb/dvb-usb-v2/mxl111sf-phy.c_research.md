# Research: sources/linux/drivers/media/usb/dvb-usb-v2/mxl111sf-phy.c

## Purpose
This file contains MxL111SF PHY and transport-interface setup helpers: reset, device mode selection, tuner power, USB output, MPEG TS input, I2S, SPI, and IDAC antenna-switch control.

## Important APIs/Data Structures
Public functions include `mxl111sf_init_tuner_demod()`, `mxl1x1sf_soft_reset()`, `mxl1x1sf_set_device_mode()`, `mxl1x1sf_top_master_ctrl()`, `mxl111sf_enable_usb_output()`, `mxl111sf_config_mpeg_in()`, `mxl111sf_init_i2s_port()`, `mxl111sf_disable_i2s_port()`, `mxl111sf_config_i2s()`, `mxl111sf_config_spi()`, and `mxl111sf_idac_config()`. Register programming arrays use `struct mxl111sf_reg_ctrl_info`.

## Control Flow
Initialization writes a fixed overwrite-default table including page switches. Mode selection writes the mode register and toggles impulse-noise filter bypass. MPEG input setup enables pin muxing, configures clock phase, serial/parallel mode, bit order, sync polarity, and valid polarity. I2S setup programs a static table and sample size. SPI setup temporarily switches to page 2, toggles the SPI bit, then restores page 0.

## Dependencies
The file depends on `mxl111sf-phy.h`, `mxl111sf-reg.h`, and the core MXL register access/programming APIs. Constants for TSIF, I2S, SPI, and IDAC fields come from `mxl111sf-reg.h`.

## Integration Points
`mxl111sf.c` calls these helpers during frontend attach, frontend init/sleep, endpoint-specific streaming control, tuner tune flow, and antenna path selection. `mxl111sf-tuner.c` calls top-master control through its config table.

## Risks
Several functions continue after `mxl_fail(ret)` without immediate return, so later writes may run after earlier failures. Page-switching code must always restore the expected page or later register access will target the wrong bank. Transport mode settings must match endpoint and external demod wiring.

## Test/Build Signals
Build requires the MXL core register APIs. Runtime signals include successful chip reset, tuner/demod init, stable DVB-T/ATSC/MH streaming over configured endpoints, and antenna path switching via IDAC without RF loss.
