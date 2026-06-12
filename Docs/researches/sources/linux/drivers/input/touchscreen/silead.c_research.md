# Research: sources/linux/drivers/input/touchscreen/silead.c

## Purpose
`silead.c` drives Silead GSL/MSSL I2C touchscreens. It handles firmware loading, EFI/platform firmware fallback, optional pen input, optional soft home button reporting, regulator and power GPIO control, stuck-controller recovery, and suspend/resume.

## Important APIs/Data Structures
`struct silead_ts_data` stores the I2C client, power GPIO, touch and pen input devices, regulators, firmware name, touchscreen properties, chip ID, MT position/slot arrays, optional EFI firmware axis min/max, pen support state, pen resolution, and pen release debounce. `struct silead_fw_data` is a firmware entry with register offset and value. The driver uses `firmware_request_nowarn()`, `firmware_request_platform()`, `i2c_smbus_write_i2c_block_data()`, `input_mt_assign_slots()`, runtime PM for stuck-bus recovery, and regulator bulk APIs.

## Control Flow
Probe verifies I2C/SMBus capabilities, allocates state, derives a default firmware name from ACPI or I2C ID, reads properties, requires an IRQ, enables `vddio` and `avdd`, gets optional power GPIO, and runs `silead_ts_setup()`. Setup optionally performs the stuck-controller workaround, toggles power, reads chip ID, initializes/reset registers, loads firmware, starts the controller, and checks status `0x5A5A5A5A`. The touch input device is then registered with MT slots and optional `KEY_LEFTMETA`; optional pen input is registered separately. The threaded IRQ reads the data block, handles pen packets if present, otherwise parses up to ten touches, filters softbutton pseudo-contacts, assigns slots, and syncs the frame. Resume powers on, resets, starts up, and reloads firmware on a second try if status is bad.

## Dependencies
Dependencies include I2C plus SMBus block read/write, firmware loader with optional platform fallback, ACPI/OF/I2C matching, regulator framework, GPIO descriptors, PM runtime, input MT/touchscreen helpers, and device properties such as `firmware-name`, `silead,efi-fw-min-max`, `silead,pen-supported`, and `silead,stuck-controller-bug`.

## Integration Points
The I2C driver is named `silead_ts`, with multiple GSL/MSSL I2C IDs, ACPI IDs, and OF compatibles. Firmware paths live under `silead/*.fw` unless overridden. Standard touchscreen properties shape both touch and pen coordinates. The platform firmware fallback can come from x86 touchscreen DMI infrastructure outside this file.

## Risks
Firmware availability is critical; filesystem firmware is preferred, while EFI fallback can change calibration and disables pen support. The stuck-controller workaround intentionally triggers a failing transfer after power-off so the I2C adapter can recover the bus. Pen detection uses specific packet bytes and a six-frame release debounce, so unsupported firmware can misclassify data. There is a likely typo in pen registration assigning `data->input->id.bustype` instead of `data->pen_input->id.bustype`. Resume may require firmware reload if the controller loses state.

## Test/Build Signals
Build with Silead, firmware loader, ACPI/OF as needed, regulator, GPIO, and PM support. Runtime tests should cover firmware load from filesystem and platform fallback, chip ID logging, MT events and softbutton behavior, optional pen events, stuck-controller recovery on affected ACPI systems, suspend/resume with status retry, and absence of IRQ handling before setup completes.
