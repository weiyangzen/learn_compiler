# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_cfg_services.c

## Purpose
This file parses `GENERAL/ServicesEnabled` into validated service masks and normalized strings. It rejects unknown tokens, duplicates, and too many concurrent services, then lets family code query either the raw mask or a higher-level composed service mode.

## Important APIs/Data Structures
Important data is the `adf_cfg_services[]` token table. Key APIs are `adf_parse_service_string()`, `adf_get_service_mask()`, `adf_get_service_enabled()`, `adf_srv_to_cfg_svc_type()`, and `adf_is_service_enabled()`.

## Control Flow
The core flow is `adf_service_string_to_mask()`: tokenize on `;`, resolve each token to a service bit, reject duplicates and excess services, and optionally ask the family `services_supported()` callback to validate the combination. Query helpers then turn that mask into composed service modes or ring-map checks.

## Dependencies
It depends on the config store, config strings, family hw-data callbacks, and standard string/bit helpers.

## Integration Points
It is the interpreter between text configuration and the service-sensitive hw-data logic in the gen4 and gen6 family files.

## Risks
The main risks are enum/table drift and policy split between generic parsing and family callbacks. A string can be syntactically valid but still unsupported for one family.

## Test/Build Signals
Signals include several compile-time `static_assert()` checks and explicit runtime errors for invalid service strings. There are no standalone tests.
