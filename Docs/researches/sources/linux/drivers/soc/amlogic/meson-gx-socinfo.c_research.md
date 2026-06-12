# Research: sources/linux/drivers/soc/amlogic/meson-gx-socinfo.c

## Purpose
Decodes Amlogic Meson GX-family chip identification registers and registers a Linux SoC bus device with family, revision, and package information.

## Important APIs/data structures
Static tables `soc_ids[]` and `soc_packages[]` map major/package fields to marketing names. Helper functions extract major, minor, package, and misc fields from the 32-bit `socinfo` register using `FIELD_GET`.

## Control flow
At `device_initcall`, the driver locates the `amlogic,meson-gx-ao-secure` syscon node, verifies it is available and has `amlogic,has-chip-id`, reads `AO_SEC_SOCINFO_OFFSET`, decodes names, allocates `soc_device_attribute`, registers it, and logs detected SoC information.

## Dependencies
Depends on OF, syscon/regmap, bitfield helpers, allocation APIs, and `SOC_BUS`.

## Integration points
Registers with the generic SoC bus so userspace and drivers can inspect Meson GX SoC identity. Consumes the AO secure syscon device tree binding.

## Risks
Unknown IDs produce `"Unknown"` rather than failing, which is useful for boot but loses specificity. Allocation failure returns `-ENODEV` rather than `-ENOMEM`. Static package matching relies on mask/id table correctness.

## Test/build signals
Boot logs and `/sys/devices/soc0` attributes are runtime signals. Build coverage follows `CONFIG_MESON_GX_SOCINFO`.
