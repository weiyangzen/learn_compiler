# Research: sources/linux/drivers/platform/x86/hp/hp-bioscfg/spmobj-attributes.c

## Purpose

`spmobj-attributes.c` implements Secure Platform Management support for hp-bioscfg. It exposes SPM status, key provisioning files, auth-token input, role/mechanism metadata, and helper routines for building security buffers used by BIOS setting writes.

## Important APIs/Data Structures

- `struct secureplatform_provisioning_data` mirrors the firmware SPM status payload, including state, version, features, nonce, and key moduli.
- `hp_calculate_security_buffer()` and `hp_populate_security_buffer()` build password or BEAM/Sure Admin authentication buffers.
- `update_spm_state()` reads current SPM state through `HPWMI_SECUREPLATFORM_GET_STATE`.
- Sysfs files include `is_enabled`, `sk`, `kek`, `key_mechanism`, `status`, `role`, and `auth_token`.

## Control Flow

`hp_populate_secure_platform_data()` initializes the global SPM object, reads current firmware state, clears transient key/token pointers, and creates the sysfs group under authentication. Reading `status` performs an SPM query and formats a JSON-like text status. Writing `sk` or `kek` copies the supplied key payload, sends the appropriate secure-platform command, updates mechanism on success, marks pending reboot, and frees the key buffer. Writing `auth_token` stores a token for the next setting write.

## Dependencies

The file depends on `bioscfg.h`, `hp_wmi_perform_query()`, UTF-16 conversion from `biosattr-interface.c`, and global `bioscfg_drv` state.

## Integration Points

SPM is a synthetic authentication object added by `bioscfg.c`, not a normal BIOS attribute instance. Its `auth_token` is selected by `hp_set_attribute()` before password authentication. Key provisioning can set `pending_reboot` and generate a firmware-attributes uevent.

## Risks

The status formatter indexes `spm_state_types` and `spm_mechanism_types` using firmware-provided state without explicit bounds checks. Key and auth-token writes accept raw buffers and mostly rely on firmware validation. `auth_token_store()` keeps token memory until a later clear or unload, so cleanup paths are security-sensitive.

## Test/Build Signals

Runtime validation should check SPM status reads, signing-key and endorsement-key provisioning errors/success, auth-token use in a subsequent BIOS setting write, pending reboot signaling, and cleanup of all key/token buffers on unload.
