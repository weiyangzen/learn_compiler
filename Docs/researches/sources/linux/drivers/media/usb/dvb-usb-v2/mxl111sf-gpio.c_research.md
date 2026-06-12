# Research: sources/linux/drivers/media/usb/dvb-usb-v2/mxl111sf-gpio.c

## Purpose
This file manages MxL111SF GPIO pins, pin mux modes, optional PCA9534 port expander access, and board-level mode switching for DVB-T, ATSC, and mobile DTV paths.

## Important APIs/Data Structures
`struct mxl_gpio_cfg` describes pin, direction, and value for internal GPIO configuration. Public APIs are `mxl111sf_config_pin_mux_modes()`, `mxl111sf_set_gpio()`, `mxl111sf_init_port_expander()`, and `mxl111sf_gpio_mode_switch()`. Internal helpers include `mxl111sf_set_gpo_state()`, `mxl111sf_get_gpi_state()`, `mxl111sf_config_gpio_pins()`, `pca9534_set_gpio()`, and `mxl111sf_probe_port_expander()`.

## Control Flow
Internal GPIO writes read a mux/output register, update the bit for a pin range, and write it back. Pin mux mode setup reads eight relevant registers, applies a large switch over `enum mxl111sf_mux_config`, then writes all updated registers. Port-expander initialization probes two possible PCA9534 addresses before falling back to hardware GPIO. Mode switching powers/reset-selects external ATSC/MH devices through GPIO sequences and delays.

## Dependencies
The file depends on `mxl111sf-gpio.h`, `mxl111sf-i2c.h`, `mxl111sf.h`, the parent register access APIs, Linux I2C transfer APIs, and sleep timing.

## Integration Points
`mxl111sf.c` calls these functions during frontend attach, frontend init, and stream mode changes to configure transport pins and external demod power. `mxl111sf_state` stores the selected GPIO expander type and address.

## Risks
PCA9534 access ignores the return value of some `i2c_transfer()` calls, so expander write failures may be silent. Pin mux switches write many registers; partial failure can leave mixed modes. GPIO mode sequencing relies on fixed sleep delays for external chips.

## Test/Build Signals
Build requires MXL core symbols and I2C APIs. Runtime signals include successful port-expander probe/fallback, stable frontend attach for ATSC/MH/DVB-T profiles, correct endpoint data after pin mux switching, and no regression when devices lack a PCA9534.
