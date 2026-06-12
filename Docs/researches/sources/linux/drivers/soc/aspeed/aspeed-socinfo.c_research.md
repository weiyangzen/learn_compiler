# Research: sources/linux/drivers/soc/aspeed/aspeed-socinfo.c

## Purpose
Reads ASPEED silicon identification registers and registers a generic SoC bus device with machine, family, revision, SoC ID, and optional serial number.

## Important APIs/data structures
`rev_table[]` maps masked silicon IDs to product names. `siliconid_to_name()` and `siliconid_to_rev()` decode family and revision strings. `aspeed_socinfo_init()` owns the early initialization flow.

## Control flow
At `early_initcall`, the driver finds an enabled `aspeed,silicon-id` node, maps resource 0 to read the silicon ID, optionally maps resource 1 for a 64-bit chip ID, reads the root model, allocates `soc_device_attribute`, fills decoded fields, registers the SoC device, and logs the result.

## Dependencies
Depends on OF, MMIO mapping, allocation helpers, and `SOC_BUS`.

## Integration points
Publishes ASPEED identity through the generic SoC bus and kernel boot logs. It consumes device tree silicon-id resources.

## Risks
If the silicon-id node is missing or disabled, initialization returns `-ENODEV`. Unknown IDs are reported as `"Unknown"` and revision `"??"`. Allocation failures use `-ENODEV` semantics indirectly by returning from init.

## Test/build signals
Build follows `CONFIG_ASPEED_SOCINFO`. Runtime validation includes boot log line `ASPEED ... rev ...` and `/sys/devices/soc0` attributes.
