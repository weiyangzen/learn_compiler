# Research: sources/linux/drivers/input/misc/soc_button_array.c

## Purpose
ACPI SoC tablet button-array driver. It converts ACPI-described GPIO buttons and switches into child `gpio-keys` platform devices, handling Windows tablet button conventions and device quirks.

## Important APIs/Data Structures
`struct soc_button_info` describes button name, ACPI GPIO index, event type/code, autorepeat, wakeup, and polarity. `struct soc_device_data` supplies static button tables or validation callbacks. `struct soc_button_data` tracks the two child devices. DMI tables handle low-level IRQ quirks and invalid ACPI indexes.

## Control Flow
Probe selects static ACPI match data or parses ACPI0011 `_DSD` button descriptors. It verifies GPIO resources, allocates private data, then creates up to two `gpio-keys` children split by autorepeat. Child creation resolves each ACPI index to GPIO/IRQ, skips missing or blacklisted GPIOs, applies level-low IRQ workaround when needed, fills `gpio_keys_platform_data`, and registers a `gpio-keys` platform device. Remove unregisters children.

## Dependencies
Depends on ACPI, DMI, GPIO descriptors, IRQ configuration, `gpio-keys` platform data, and platform-device registration.

## Integration Points
ACPI IDs include `PNP0C40`, `INT33D3`, `ID9001`, `ACPI0011`, `MSHW0028`, and `MSHW0040`. This driver delegates actual input reporting to `gpio-keys`.

## Risks
Firmware quirks are central: wrong GPIO indexes can steal GPIOs from other drivers, and lid AML can rewrite IRQ type. ACPI0011 parsing accepts only known HID usage combinations. Ignoring `-EPROBE_DEFER` for GPIO lookup is intentional for virtual GPIOs but may skip late real providers.

## Test/Build Signals
Build requires ACPI/GPIO/gpio-keys types. Runtime signals are correct child creation count, proper wake/autorepeat split, DMI workaround application, and expected key/switch events on target tablets.
