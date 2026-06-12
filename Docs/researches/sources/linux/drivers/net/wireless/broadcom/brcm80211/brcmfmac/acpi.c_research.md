# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/acpi.c

## Purpose
This file extracts ACPI-provided board customization for brcmfmac devices, currently using Apple-oriented properties to populate board type and antenna SKU settings.

## Important APIs/Data Structures
The sole public function is `brcmf_acpi_probe(struct device *dev, enum brcmf_bus_type bus_type, struct brcmf_mp_device *settings)`. It reads the ACPI `module-instance` string and optional `RWCV` method buffer, storing results into `settings->board_type` and `settings->antenna_sku`.

## Control Flow
The function returns immediately when the device has no ACPI companion. If `module-instance` exists, it logs the value and creates a managed `apple,<module-instance>` board type string. If the property is missing, it returns. It then evaluates ACPI method `RWCV`; when the returned object is a buffer with at least two bytes, it allocates a three-byte managed antenna SKU string and copies the first two bytes.

## Dependencies
The file depends on Linux ACPI APIs, device-managed allocation, brcmfmac debug logging, `struct brcmf_mp_device`, and the brcmfmac common/core definitions.

## Integration Points
brcmfmac bus probe/platform-data setup calls this helper when ACPI support is compiled. The resulting board type and antenna SKU influence firmware/NVRAM selection and device-specific configuration.

## Risks
The code is intentionally narrow: without `module-instance`, it skips all ACPI customization, including `RWCV`. It assumes the first two bytes of `RWCV` are printable or at least usable as a short string. The allocated ACPI buffer is freed only on the successful buffer path in this snapshot, so unusual ACPI return objects should be reviewed for cleanup behavior.

## Test/Build Signals
Build with `CONFIG_ACPI` and `CONFIG_BRCMFMAC`. Runtime tests should cover devices with no ACPI companion, missing `module-instance`, valid Apple module instance, valid/invalid `RWCV`, and resulting firmware board-name selection.
