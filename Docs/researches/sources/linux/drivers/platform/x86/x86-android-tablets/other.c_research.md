# Research: sources/linux/drivers/platform/x86/x86-android-tablets/other.c

## Purpose
`other.c` collects non-Lenovo, non-Asus, non-Acer board descriptions for the x86-android-tablets framework. It repairs missing ACPI-described hardware on assorted tablets and a few Windows tablets with broken special-button descriptions by providing software nodes, synthetic I2C clients, platform devices, serdev links, GPIO buttons, LED descriptions, and init hooks.

## Important APIs/Data Structures
The file exports `struct x86_dev_info` instances for Advantech MICA-071, Chuwi Hi8, Cyberbook T116, CZC P10T, Medion Lifetab S10346, Nextbook Ares 8/8A, Peaq C1010, Whitelabel TM800A550L, Vexia EDU ATLA 10 5V/9V, and Xiaomi Mi Pad 2. It uses `struct x86_i2c_client_info`, `struct x86_serdev_info`, `struct software_node`, `struct property_entry`, `struct platform_device_info`, `struct led_classdev`, and a global `pwm_device *` for Mi Pad 2 touch-button backlight PWM.

## Control Flow
Most boards are declarative and are consumed by the common tablet core after DMI matching. The core registers GPIO-key software nodes for extra buttons, instantiates missing I2C devices with the specified adapter path and IRQ data, and registers platform devices such as `intel-int3496`.

The callback `chuwi_hi8_init()` aborts the Android-mode override when a normal Windows touchscreen ACPI device is present. `czc_p10t_init()` writes an EC I/O port to switch hardware buttons to Android-style scancodes. `vexia_edu_atla10_9v_init()` drives a Wi-Fi enable GPIO and reprobes the PCI SDIO controller so Wi-Fi appears. `xiaomi_mipad2_init()` obtains a PWM, registers a white LED class device, and uses `xiaomi_mipad2_brightness_set()` to keep the PWM enabled while scaling duty cycle.

## Dependencies
The file depends on the common x86-android-tablets helper layer, ACPI device detection, GPIO software-node references, PCI reprobe helpers, PWM and LED class frameworks, I2C board-info registration, platform-device registration, and shared power-supply nodes from `shared-psy-info.c`.

## Integration Points
The DMI table in the shared core references the exported `x86_dev_info` objects. Downstream consumers include gpio-keys, Goodix/Silead/EDT/HID-over-I2C touchscreens, accelerometer drivers, `vexia_atla10_ec`, RT5640, Intel PMIC/INT3496 support, Realtek serdev Wi-Fi, bq27520, KTD2026, and LED triggers.

## Risks
This file encodes board-specific electrical facts with no runtime discovery. Incorrect GPIO polarity, reset timing, IRQ source, or adapter path can prevent input, sensors, power, or Wi-Fi from working. The CZC EC port write is intentionally undocumented and should remain scoped to that DMI match. The Vexia SDIO reprobe is best-effort and warns rather than failing if the controller is not found. The Mi Pad 2 PWM is global and assumes only one matched device instance.

## Test/Build Signals
Build coverage should include x86 platform support, LED and PWM APIs, PCI helpers, and all referenced board-info structures. Runtime validation is board-specific: special keys should emit expected input events, synthetic I2C devices should probe on the intended adapters, Vexia Wi-Fi should enumerate after reprobe, Mi Pad 2 LED brightness should map to PWM duty cycle, and Chuwi Hi8 Windows-mode ACPI should not receive the Android override.
