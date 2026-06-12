# Research: sources/linux/drivers/net/ethernet/microchip/vcap/vcap_api_debugfs_kunit.c

## Purpose
`vcap_api_debugfs_kunit.c` is the KUnit test companion for VCAP debugfs support. It emulates platform callbacks, captures formatted output into buffers, and verifies raw keyset detection plus decoded/admin debug output formatting.

## Important APIs/Data Structures
- Test infrastructure mirrors the core API KUnit setup with `test_vctrl`, `test_callbacks`, `test_netdev`, `test_hw_cache`, cache/update/move tracking variables, and a `vcap_admin` fixture.
- `test_pr_buffer`, `test_pr_bufferidx`, `test_pr_idx`, and `test_prf` capture `struct vcap_output_print` output one line at a time.
- Callback fakes implement `validate_keyset`, `add_default_fields`, `cache_erase`, `cache_write`, `cache_read`, `init`, `update`, `move`, and `port_info`.
- Test cases are `vcap_api_addr_keyset_test`, `vcap_api_show_admin_raw_test`, `vcap_api_show_admin_test`, and `vcap_api_show_admin_rule_test`.
- `vcap_api_debugfs_test_suite` registers the cases with KUnit.

## Control Flow
Each test initializes a synthetic `vcap_control` and `vcap_admin` with `vcap_test_api_init`, using model data from `vcap_model_kunit.h`. The fake cache callbacks either copy stream words from the admin cache, invert mask words to match hardware-cache semantics, record update addresses, or expose counter/sticky values from `test_hw_cache`.

`vcap_api_addr_keyset_test` seeds cache streams and verifies that empty or mismatching rows return `-EINVAL`, while a valid encoded row yields one `VCAP_KFS_MAC_ETYPE` match.

`vcap_api_show_admin_raw_test` inserts an internal rule object into `admin.rules`, calls the static raw-show helper through inclusion in the implementation translation unit, and compares captured output with the expected raw address/keyset line.

`vcap_api_show_admin_test` verifies the admin metadata lines produced by `vcap_show_admin_info`.

`vcap_api_show_admin_rule_test` builds a rule with key/action metadata and expected stream content, invokes `vcap_show_admin`, and checks the complete decoded output line-by-line.

## Dependencies
- Includes KUnit, `vcap_api.h`, `vcap_api_client.h`, `vcap_api_debugfs.h`, and `vcap_model_kunit.h`.
- It is not a standalone module in this layout; `vcap_api_debugfs.c` includes it under `CONFIG_VCAP_KUNIT_TEST`, giving tests access to static debugfs helpers.
- Depends on the implementation functions from `vcap_api.c` for raw keyset detection, decode, name lookup, and rule freeing.

## Integration Points
- Validates the debugfs formatting contract consumed by developers during VCAP diagnostics.
- Reuses the same fake platform callback shape as the core VCAP API tests, so debugfs tests also exercise the callback protocol expected from real drivers.
- Provides regression coverage for expected strings, making formatting changes visible to test authors.

## Risks
- Because tests compare exact strings, intentional output changes require coordinated test updates.
- The fake cache is simplified and does not cover all hardware behavior, timing, or multi-admin concurrency.
- Inclusion from `vcap_api_debugfs.c` means static helper coverage is strong, but the test file depends on implementation-local symbols and is tightly coupled to file structure.

## Test/Build Signals
- The suite is registered with `kunit_test_suite(vcap_api_debugfs_test_suite)`.
- Build requires `CONFIG_VCAP_KUNIT_TEST`; practical debugfs implementation coverage also depends on compiling `vcap_api_debugfs.c`.
- Passing tests signal that raw keyset discovery and debugfs formatting still match the expected model fixtures and callback behavior.
