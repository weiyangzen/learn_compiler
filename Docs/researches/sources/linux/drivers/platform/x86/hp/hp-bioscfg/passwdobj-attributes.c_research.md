# Research: sources/linux/drivers/platform/x86/hp/hp-bioscfg/passwdobj-attributes.c

## Purpose

`passwdobj-attributes.c` implements hp-bioscfg password authentication objects. It exposes password state and policy metadata, accepts current/new password writes into kernel memory for later authenticated setting changes, and clears stored credentials after use.

## Important APIs/Data Structures

- `struct password_data` instances live in `bioscfg_drv.password_data`.
- `hp_get_password_instance_for_type()` finds password objects by display name, especially `Setup Password`.
- `hp_clear_all_credentials()` zeroes stored passwords and frees any SPM auth token.
- Sysfs files include `is_enabled`, `min_password_length`, `max_password_length`, `current_password`, `new_password`, `role`, `mechanism`, and `encodings`.
- `expected_password_types[]` validates package layout.

## Control Flow

Population reads password metadata from package or buffer WMI data, creates authentication kobjects, and exposes the password sysfs group. Writes to `current_password` and `new_password` copy a validated single-line password into the matching instance. Later, `hp_set_attribute()` retrieves the Setup Password instance and uses `current_password` unless an SPM auth token is present. Shared attribute stores clear credentials after each attempted setting write.

## Dependencies

The file depends on `bioscfg.h`, the HP password WMI GUID, sysfs/kobject APIs, common parsing helpers, and the SPM data field in global driver state.

## Integration Points

Password objects live under `/authentication/` and feed the transport in `biosattr-interface.c`. They also share credential cleanup with SPM authentication tokens.

## Risks

`new_password_store()` calls `store_password_instance(..., true)`, so it stores into `current_password` rather than `new_password`; that is a notable behavior risk for password-change flows. Password data resides temporarily in kernel memory and must be cleared reliably. Validation returns firmware-style `INVALID_BIOS_AUTH` for some local failures, which is positive and then treated as count by `store_password_instance()` unless converted carefully.

## Test/Build Signals

Tests should cover password length policy, single-line enforcement, credential clearing after BIOS setting writes, role/mechanism output for Setup and Power-On password objects, and password package/buffer parsing. A targeted review or runtime test should verify the `new_password_store()` destination behavior.
