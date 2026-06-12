# Research: sources/linux/drivers/net/ipa/ipa_resource.c

## Purpose
`ipa_resource.c` programs IPA source and destination resource group limits from platform data. These limits partition internal IPA resource pools among endpoint resource groups.

## Important APIs/Data Structures
The public API is `ipa_resource_config()`. It consumes `struct ipa_resource_data`, `struct ipa_resource`, and `struct ipa_resource_limits` from IPA data definitions. It writes resource group registers using field IDs `X_MIN_LIM`, `X_MAX_LIM`, `Y_MIN_LIM`, and `Y_MAX_LIM`.

## Control Flow
Configuration first validates that source and destination group counts are nonzero and no greater than `IPA_RESOURCE_GROUP_MAX`, and that unsupported higher resource groups have zero limits. For each source resource type and destination resource type, it writes group limits in register pairs: groups 0/1, 2/3, 4/5, and 6/7 when present.

`ipa_resource_config_common()` encodes one or two group limits into a register instance indexed by resource type. Separate source and destination helpers select the correct register ID sequence.

## Dependencies
Dependencies include IPA data tables, register helpers, MMIO writes, and `IPA_RESOURCE_GROUP_MAX`. Register availability is version-dependent through `ipa_reg()`.

## Integration Points
`ipa_main.c` calls this during `ipa_config()` after endpoint/table configuration and before modem notifier setup. Endpoint configuration assigns each endpoint to a resource group; this file defines the limits those groups receive.

## Risks
There is no deconfig; reset or later reconfiguration must rely on hardware reset or overwriting values. Bad platform resource counts or nonzero limits for unsupported groups cause probe failure. Source/destination group counts must align with hardware register availability for the IPA version.

## Test/Build Signals
`BUILD_BUG_ON(IPA_RESOURCE_GROUP_MAX > 8)` protects the fixed register-pair programming model. Runtime failures return `-EINVAL` for invalid limits. Successful probe with traffic implies resource limits did not starve required endpoint groups.
