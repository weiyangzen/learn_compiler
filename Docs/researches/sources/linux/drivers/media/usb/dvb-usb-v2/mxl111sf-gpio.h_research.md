# Research: sources/linux/drivers/media/usb/dvb-usb-v2/mxl111sf-gpio.h

## Purpose
This header declares the GPIO, GPIO-mode, and pin-mux interface used by the MxL111SF USB driver.

## Important APIs/Data Structures
Public functions are `mxl111sf_set_gpio()`, `mxl111sf_init_port_expander()`, `mxl111sf_gpio_mode_switch()`, and `mxl111sf_config_pin_mux_modes()`. The file defines mode constants `MXL111SF_GPIO_MOD_DVBT`, `MXL111SF_GPIO_MOD_MH`, and `MXL111SF_GPIO_MOD_ATSC`, plus `enum mxl111sf_mux_config` for parallel/serial TS output, GPIO mode, serial/SPI/parallel TS input, and BT656/I2S mode.

## Control Flow
There is no runtime logic in the header. Callers select a mode or mux enum, and `mxl111sf-gpio.c` performs register and GPIO sequencing.

## Dependencies
It includes `mxl111sf.h` for `struct mxl111sf_state`. The definitions depend on the MxL111SF register model implemented by the GPIO source file.

## Integration Points
`mxl111sf.c` uses these declarations during frontend initialization and streaming setup. The PHY helper and tuner/demod paths rely indirectly on pin mux correctness for TS, I2S, and SPI data movement.

## Risks
The enum names encode hardware routing assumptions. Passing a mux mode inconsistent with the selected frontend endpoint can produce no transport stream even though attach succeeds.

## Test/Build Signals
Build signals are prototype compatibility and successful inclusion from `mxl111sf.c` and `mxl111sf-gpio.c`. Runtime signals are correct GPIO mode changes for ATSC/MH/DVB-T and successful stream delivery after mux changes.
