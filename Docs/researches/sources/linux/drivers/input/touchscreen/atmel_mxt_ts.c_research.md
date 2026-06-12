# Research: sources/linux/drivers/input/touchscreen/atmel_mxt_ts.c

## Purpose
`atmel_mxt_ts.c` is a full-featured I2C driver for Atmel/Microchip maXTouch touchscreen and touchpad controllers. It handles object-table discovery, message processing, multitouch reporting, key/button objects, configuration update files, firmware flashing through bootloader mode, power management, wake/reset GPIOs, and optional V4L2 diagnostic capture.

## Important APIs/Data Structures
`struct mxt_data` is the primary per-device state: I2C client, input device, object table and info block, report ID ranges, T5/T6/T7/T9/T15/T19/T44/T97/T100 addresses, completions for bootloader/reset/CRC, regulator and GPIO handles, keymaps, suspend mode, touchscreen properties, and debug/V4L2 state. `struct mxt_info` and `struct mxt_object` represent the controller info block and object table. `struct mxt_cfg` represents parsed config firmware memory, and `struct mxt_dbg` backs optional T37 diagnostic video output.

Key APIs include raw I2C register read/write helpers, `request_firmware()`, regulator bulk APIs, GPIO descriptors, threaded IRQs with `IRQF_NO_AUTOEN`, input MT helpers, common touchscreen property parsing, sysfs device attributes, V4L2/videobuf2 when enabled, and DMI/ACPI/OF matching.

## Control Flow
Probe rejects devices without firmware properties and skips ACPI bootloader-mode addresses, allocates state, initializes completions, chooses suspend behavior with a Chromebook DMI quirk, parses key/button properties, gets regulators and reset/wake GPIOs, requests the disabled threaded IRQ, powers the chip, releases reset, reads wakeup method, and calls `mxt_initialize()`. Initialization discovers whether the device is in bootloader or application mode, reads the info block/object table, maps report IDs, checks interrupt retrigger behavior, acquires IRQ, requests optional config firmware, configures objects, creates the input device, and initializes debug capture.

Interrupts route bootloader transitions to `bl_completion`; otherwise they process messages. Message flow reads T44/T5 when available or loops until an invalid report ID, dispatches T6 status/CRC/reset messages, T9 legacy multitouch, T15/T97 key arrays, T100 multitouch/special tools, and T19 GPIO keys, then syncs input. Config update parses raw object-instance records, writes object memory, recalculates CRC, backs up to nonvolatile memory, and resets. Firmware update sysfs enters bootloader, writes framed firmware with CRC acknowledgements and retries, then reinitializes the application.

## Dependencies
The driver depends on I2C, input MT, firmware loading, regulators `vdda` and `vdd`, optional reset/wake GPIOs, IRQ support, device properties, and optional V4L2/videobuf2. It supports OF compatibles, ACPI IDs, and I2C IDs.

## Integration Points
The driver name is `atmel_mxt_ts`; OF compatibles include `"atmel,maxtouch"` and deprecated aliases. ACPI IDs distinguish touchscreen/touchpad. Sysfs exposes `fw_version`, `hw_version`, `object`, and writable `update_fw`. Firmware/config files use the driver's maXTouch formats, and optional keymaps come from `linux,gpio-keymap` or `linux,keycodes`.

## Risks
The file has a broad state machine: bootloader/application modes, disabled IRQ during reset, completions, and object-table-derived report IDs must remain synchronized. Config and firmware updates can temporarily remove input/object state and depend on precise CRC/reset timing. T44 count bounds, max report IDs, and message buffer sizing protect the IRQ path and should not be loosened. Wake GPIO behavior varies by hardware wiring, and suspend mode changes for specific DMI systems. Optional V4L2 diagnostic paths add a second user-facing interface with separate locking.

## Test/Build Signals
Build should cover I2C/input/regulator/GPIO paths and, when enabled, V4L2 diagnostic code. Runtime checks include regulator enable, reset/wake timing, info-block CRC, object-table parsing, IRQ acquisition, input device creation for T9 or T100, keymap reporting for T15/T19/T97, sysfs version/object reads, config firmware application, firmware flashing error paths, suspend/resume from both deep-sleep and T9-control modes, and CHG/RETRIGEN behavior on edge-triggered IRQs.
