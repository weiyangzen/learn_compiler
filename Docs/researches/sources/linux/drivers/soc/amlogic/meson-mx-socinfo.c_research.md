# Research: sources/linux/drivers/soc/amlogic/meson-mx-socinfo.c

## Purpose
Registers SoC bus identity information for older Amlogic Meson6/Meson8/Meson8b/Meson8m2 ARM SoCs.

## Important APIs/data structures
Helpers `meson_mx_socinfo_revision()` and `meson_mx_socinfo_soc_id()` map major, misc, and metal revision values to revision and SoC ID strings. The `meson_mx_socinfo_analog_top_ids` match table locates optional metal revision data.

## Control flow
At `device_initcall`, the driver looks up assist and bootrom syscons, optionally reads analog-top metal revision, reads major and misc versions, allocates SoC attributes, copies the root model as machine, computes revision and SoC ID, registers a SoC bus device, and logs the result.

## Dependencies
Depends on syscon/regmap, OF node lookup, allocation helpers, and `SOC_BUS`.

## Integration points
Publishes Meson MX SoC identity through the generic SoC bus and depends on DT nodes compatible with `amlogic,meson-mx-assist`, `amlogic,meson-mx-bootrom`, and optional analog-top compatibles.

## Risks
If required syscon nodes are missing, initialization fails early. Metal revision heuristics are hard-coded and may mislabel newer variants. The root `model` pointer is stored from OF property data without duplication, matching common SoC bus patterns but relying on OF data lifetime.

## Test/build signals
Boot logs and SoC bus sysfs attributes verify runtime behavior. Build coverage follows `CONFIG_MESON_MX_SOCINFO`.
