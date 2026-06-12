# Research: sources/linux/drivers/input/touchscreen/stmfts.c

## Purpose
`stmfts.c` drives STMicroelectronics FTS I2C touchscreens. It powers and initializes the controller, parses stacked touch/hover/key/status events, exposes firmware and configuration metadata through sysfs, supports runtime/system PM, and optionally manages touch-key LEDs.

## Important APIs/Data Structures
`struct stmfts_data` stores the I2C client, input device, optional LED class device, mutex, touchscreen properties, two regulators, optional `ledvdd`, chip/firmware/config IDs, event buffer, command completion, key/LED/hover/running flags. `stmfts_read_events()` uses raw `i2c_transfer()` to read 256 bytes, exceeding SMBus block limits. `stmfts_command()` writes a command and waits for completion signaled when event parsing sees controller-ready/status events.

## Control Flow
Probe checks I2C capabilities, allocates state, initializes mutex and completion, gets `vdd`/`avdd`, creates input, parses touchscreen properties, sets MT/hover/key axes and optional KEY_MENU/KEY_BACK, initializes ten direct slots, requests a threaded IRQ with `IRQF_NO_AUTOEN`, powers on, registers managed power-off, registers input, optionally registers LED classdev for key LEDs, and enables runtime PM. Power-on enables regulators, reads controller info, enables IRQ, performs system reset, sleep out, optional mutual/self tuning, force calibration, and then sleeps the device. Input open resumes runtime PM, enables MT sensing, optional hover, and optional key sensing; close disables them and puts runtime PM.

## Dependencies
The driver depends on I2C plus SMBus byte/block support, regulator framework, LED classdev support, threaded IRQs, completions, mutexes, runtime PM, OF matching, and input MT/touchscreen helpers.

## Integration Points
The I2C driver name is `stmfts`, with OF compatible `st,stmfts`. Sysfs attributes include `chip_id`, `chip_version`, `fw_ver`, `config_id`, `config_version`, `status`, and read/write `hover_enable`. The optional `touch-key-connected` property enables key events and attempts LED regulator/classdev registration. PM hooks call full regulator power-off for system sleep and command sleep-in/out for runtime PM.

## Risks
Command completion depends on IRQ delivery and event parsing after IRQ is enabled; IRQ or controller-ready failures produce timeouts. Optional tuning warnings are nonfatal, but force calibration is required. `hover_enable` can issue I2C commands while the device is running and is protected by a mutex; tests should exercise this path with concurrent IRQs. LED support is optional and failure leaves touchscreen operation intact. Event parsing syncs after individual events, not once after all events.

## Test/Build Signals
Build with STMFTS, regulators, LEDS_CLASS, I2C, OF, and PM. Runtime checks should verify sysfs metadata, command completion during power-on, MT enter/motion/leave reports, hover events and `hover_enable`, optional key and LED operation, runtime open/close transitions, and system suspend/resume power cycling.
