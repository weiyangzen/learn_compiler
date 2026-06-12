# Research: sources/linux/arch/powerpc/platforms/pseries/firmware.c

## Purpose
This file discovers pSeries firmware feature bits very early in boot by scanning the flattened device tree for RTAS hypertas capabilities and architecture vector 5 feature flags.

## Important APIs/data structures
Two static lookup tables drive the mapping: `hypertas_fw_features_table[]` maps RTAS function-name strings to `FW_FEATURE_*` bits, and `vec5_fw_features_table[]` maps architecture vector 5 feature positions to additional feature bits. `fw_hypertas_feature_init()` and `fw_vec5_feature_init()` populate `powerpc_firmware_features`, while `pseries_probe_fw_features()` is the exported entry point.

## Control flow
`pseries_probe_fw_features()` calls `of_scan_flat_dt()` with `probe_fw_features()`. That callback only examines depth-1 nodes. When it sees `rtas`, it parses the `ibm,hypertas-functions` string list, matches names or wildcard prefixes, and sets the corresponding firmware feature bits, also asserting `FW_FEATURE_LPAR`. When it sees `chosen`, it parses `ibm,architecture-vec-5` and sets feature bits by index/mask. Secure guests then explicitly clear `FW_FEATURE_PUT_TCE_IND` if it was advertised but incompatible with the secure-guest model.

## Dependencies
The file depends on flattened device-tree scanning, powerpc firmware feature bit definitions, and secure-guest detection through `is_secure_guest()`.

## Integration points
Other pSeries files rely on `firmware_has_feature()` checks that ultimately depend on the feature mask populated here. That includes SPLPAR logic, CMM, DTL, secure-guest support, RTAS-dependent facilities, and various hypervisor-call wrappers.

## Risks
This runs extremely early, before the device tree is unflattened, so mistakes here affect the entire platform feature model. String-based hypertas matching depends on firmware naming conventions, including wildcard suffix handling. If firmware advertises inconsistent features, later subsystems may enable code paths that are not actually safe.

## Test/build signals
There is no initcall in this file; it must be invoked by early pSeries setup code before later feature checks. A correct build/boot shows downstream `firmware_has_feature()` decisions matching the platform's real capabilities, especially for SPLPAR, DRC info, VPHN, SVM, and storage or energy-related hypervisor features.
