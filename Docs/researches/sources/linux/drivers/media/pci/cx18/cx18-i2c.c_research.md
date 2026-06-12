# Research: sources/linux/drivers/media/pci/cx18/cx18-i2c.c

## Purpose
This file initializes the two CX23418 I2C buses, implements bit-banged I2C line callbacks over CX18 registers, and registers board subdevices such as tuners, EEPROM, CS5345, and Hauppauge IR controllers.

## Important APIs/Data Structures
Public functions are `init_cx18_i2c()`, `exit_cx18_i2c()`, `cx18_i2c_register()`, and `cx18_find_hw()`. Static arrays map `CX18_HW_*` bit positions to I2C addresses, buses, and device names. `cx18_i2c_algo_template` supplies `i2c-algo-bit` callbacks. `cx18_i2c_new_ir()` prepares IR platform data.

## Control Flow
I2C init prepares two adapters and algorithm callback data, resets/enables I2C hardware clocks, resets the hardware block, configures edge interrupts, clears stale I2C interrupts, sets both buses near 100 kHz, resets I2C slaves through GPIO reset control, and registers both bit-banged adapters. Subdevice registration handles tuners specially by probing radio/demod/TV address lists, handles Hauppauge IR with scanned device creation, and creates fixed-address V4L2 I2C subdevices for other components. Exit disables buses and deletes adapters.

## Dependencies
It depends on local driver/IO/card/GPIO/IRQ headers, Linux I2C and `i2c-algo-bit`, V4L2 subdevice helpers, and IR keyboard platform data.

## Integration Points
Probe calls `init_cx18_i2c()` before EEPROM and subdevice detection. `cx18_init_subdevs()` calls `cx18_i2c_register()` based on card `hw_all`. `cx18_find_hw()` lets the driver cache subdevice pointers such as `sd_av` and external mux.

## Risks
The `hw_addrs`, `hw_bus`, and `hw_devicenames` arrays must match `CX18_HW_*` bit ordering. Bus selection errors make devices invisible. I2C reset timing depends on card GPIO descriptors. Interrupt handling for I2C is explicitly not implemented beyond clearing stale bits.

## Test/Build Signals
Build validates I2C/V4L2/IR APIs. Runtime signals include both adapters registered, EEPROM reads succeeding, tuner/demod subdevices detected at expected addresses, and clean adapter deletion on removal.
