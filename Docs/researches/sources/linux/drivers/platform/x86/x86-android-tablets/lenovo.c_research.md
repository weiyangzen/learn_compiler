# Research: sources/linux/drivers/platform/x86/x86-android-tablets/lenovo.c

## Purpose
`lenovo.c` provides board descriptions and init quirks for Lenovo x86 Android tablets with incomplete or incorrect ACPI tables. It supplies missing I2C, SPI, serdev, GPIO-key, software-node, power-supply, backlight, codec, touchscreen, and power-off metadata to the shared x86-android-tablets DMI framework.

## Important APIs/Data Structures
The exported data objects are `lenovo_yogabook_x90_info`, `lenovo_yogabook_x91_info`, `lenovo_yoga_tab2_830_1050_info`, `lenovo_yoga_tab2_1380_info`, and `lenovo_yt3_info`, all `struct x86_dev_info`. Per-board arrays use `struct x86_i2c_client_info`, `struct x86_spi_dev_info`, `struct x86_serdev_info`, `struct platform_device_info`, `struct software_node`, and `struct property_entry`.

Important local state includes LP8557 platform data variants, Arizona/Crystal Cove GPIO software nodes, shared `rmi_device_platform_data` for Yoga Tab 2 touchscreens, WM5102 codec software-node data, sys-off handler storage, and Arizona microphone-detect platform data for the Yoga Tab 3 Pro.

## Control Flow
The shared tablet core matches a Lenovo DMI entry and consumes the selected `x86_dev_info`. Most entries are declarative: the core registers software nodes, loads listed modules, instantiates I2C/SPI/platform/serdev devices, and maps IRQ data. Board-specific `init` callbacks do the imperative work.

`lenovo_yb1_x90_init()` enables PMIC regulators used by Yoga Book touchscreens. `lenovo_yoga_tab2_830_1050_init()` first probes a Crystal Cove bootstrap GPIO to distinguish 830 and 1050 variants, adjusts touchscreen axis mapping and accelerometer node for the 830, finds the SPI WM5102 codec, registers a pinctrl mapping for its 32 kHz clock, adds its software node, and registers an EFI power-off handler. The 1380 init reuses codec and power-off setup. `lenovo_yt3_init()` configures charger `/CE` and OTG GPIOs, then enables touchscreen regulators.

## Dependencies
This file depends on the shared x86-android-tablets helper contracts, GPIO machine/property APIs, ACPI path-based adapter lookup handled by the core, Intel PMIC MIPI sequence helpers, pinctrl mappings, SPI/I2C board-info registration, LP8557 backlight platform data, bq24190 charger platform data, RMI touchscreen platform data, Arizona MFD platform data, EFI reset services, and sys-off registration.

## Integration Points
`dmi.c` references the exported `x86_dev_info` objects. `core.c` instantiates the described devices and calls `.init`/`.exit`. The instantiated device names and software nodes are consumed by downstream drivers such as bq27xxx, bq24190/bq25890, Goodix, HiDeep, RMI4, LP8557, WM5102, GPIO keys, and Lenovo-specific fast charger or touch-keyboard switch drivers.

## Risks
Many entries encode hardcoded board wiring; wrong ACPI adapter paths, GPIO chip labels, GPIO polarity, IRQ trigger type, or I2C addresses can make devices fail to probe or misbehave electrically. The Yoga Tab 2 codec init has staged resource ownership: device references, pinctrl mappings, pinctrl handles, software nodes, and sys-off handlers must be unwound by the matching exit path. The power-off override deliberately takes precedence over ACPI power-off to avoid hangs; changing priority can regress shutdown. Several PMIC regulator writes ignore return status, so hardware sequencing issues may only appear as downstream probe failures.

## Test/Build Signals
Build coverage requires the x86 platform tablet support and the referenced helper headers and platform-data types. Runtime signals include DMI match logs, successful creation of listed I2C/SPI/platform/serdev devices, working touchscreen/backlight/fuel-gauge/codec/lid switch behavior, correct 830 vs 1050 detection, clean EFI poweroff on Yoga Tab 2 models, and no resource leaks or stale codec nodes after module removal.
