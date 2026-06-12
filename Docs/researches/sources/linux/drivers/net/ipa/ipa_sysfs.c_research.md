# Research: sources/linux/drivers/net/ipa/ipa_sysfs.c

## Purpose
`ipa_sysfs.c` defines read-only sysfs attribute groups for IPA version, offload features, endpoint IDs, and legacy modem endpoint IDs. These groups are attached to the platform device by the main driver.

## Important APIs/Data Structures
Exported objects are `ipa_attribute_group`, `ipa_feature_attribute_group`, `ipa_endpoint_id_attribute_group`, and `ipa_modem_attribute_group`. Helpers include `ipa_version_string()`, `ipa_offload_string()`, `endpoint_id_attr_show()`, and visibility callback `ipa_endpoint_id_is_visible()`.

Attributes include `version`, `feature/rx_offload`, `feature/tx_offload`, `endpoint_id/modem_rx`, `endpoint_id/modem_tx`, `modem/rx_endpoint_id`, and `modem/tx_endpoint_id`.

## Control Flow
Sysfs show callbacks recover `struct ipa` via `dev_get_drvdata()`. Version/offload callbacks format strings with `sysfs_emit()`. Endpoint ID callbacks use `dev_ext_attribute.var` to store an `enum ipa_endpoint_name`, map it through `ipa->name_map`, and print the hardware endpoint ID. The endpoint_id group hides attributes whose endpoint name is not defined.

## Dependencies
Dependencies include Linux device/sysfs APIs, `struct ipa`, endpoint name map, and IPA version enum values. Offload naming is version-derived: pre-v4.5 reports MAPv4, v4.5+ reports MAPv5.

## Integration Points
`ipa_main.c` installs these groups through `dev_groups` in the platform driver. Endpoint initialization must populate `ipa->name_map` before endpoint ID reads are meaningful.

## Risks
Legacy `modem` group attributes do not use the visibility callback, so they assume AP modem endpoints exist; the endpoint validator enforces those mandatory endpoints. Adding new endpoint attributes should include visibility handling if optional.

## Test/Build Signals
Runtime signals are the presence and contents of sysfs files under the IPA device. Build signals include exported attribute group linkage with `ipa_main.c` and enum coverage in `ipa_version_string()`.
