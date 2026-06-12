# Research: sources/linux/security/keys/trusted-keys/trusted_pkwm.c

## Purpose
Provides an IBM PowerVM Key Wrapping Module trusted-key backend using PLPKS hypervisor wrapping and unwrapping calls.

## Important APIs and Data Structures
- `pkwm_trusted_key_ops` declares a non-migratable provider.
- `getoptions()` parses optional `wrap_flags=%s` into `struct trusted_pkwm_options`.
- `trusted_options_alloc()` allocates generic trusted options plus PKWM-private options.
- `plpks_wrap_object()`, `plpks_unwrap_object()`, `plpks_wrapping_is_supported()`, and `plpks_gen_wrapping_key()` provide the substrate.

## Control Flow
Initialization verifies hypervisor wrap support, generates the default wrapping key, and registers `key_type_trusted`. Sealing parses options, allocates page-aligned input storage, copies the plain key, calls `plpks_wrap_object()`, and copies the returned wrapped blob into `p->blob`. Unsealing allocates aligned input, unwraps through PLPKS, and copies the plain key back into `p->key`.

## Dependencies
Depends on `asm/plpks.h`, parser helpers, trusted-key core types, and Power pSeries PLPKS support.

## Integration Points
Registered in `trusted_core.c` as the `pkwm` source. The common trusted key type handles datablob command parsing and exposes the sealed blob to userspace.

## Risks
The aligned allocations use `ALIGN(input_len, 4096)` but copy only the key/blob length; callers must ensure PLPKS does not read uninitialized padding. Option validation limits `wrap_flags` to `0..2`. Output buffers returned by PLPKS are freed with `kfree()` and must be valid kernel allocations.

## Test/Build Signals
Requires `CONFIG_PSERIES_PLPKS`. Runtime tests should exercise unsupported-interface `-ENODEV`, wrapping key generation failure, wrap/unseal round trips, invalid `wrap_flags`, and expected non-migratable update rejection in the core.
