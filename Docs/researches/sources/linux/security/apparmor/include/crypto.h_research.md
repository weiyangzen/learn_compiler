# Research: sources/linux/security/apparmor/include/crypto.h

## Purpose
This header declares optional hashing support for AppArmor policy and profiles. It lets builds with `CONFIG_SECURITY_APPARMOR_HASH` compute hashes for loaded policy data while providing harmless stubs in builds without hashing.

## Important APIs/data structures
`init_profile_hash()` initializes hash support in enabled builds. `aa_hash_size()` reports digest size. `aa_calc_hash()` hashes arbitrary data, and `aa_calc_profile_hash()` stores or computes a profile hash from serialized policy bytes and an ABI version. When hashing is disabled, `aa_calc_hash()` returns `NULL`, `aa_calc_profile_hash()` returns success, and `aa_hash_size()` returns zero.

## Control flow
Callers can invoke the hashing functions without wrapping their own preprocessor checks. In hash-enabled builds the real functions execute; otherwise the inline stubs make hash calculation a no-op while preserving load flow.

## Dependencies
The header includes `policy.h` for `struct aa_profile`. It is controlled entirely by `CONFIG_SECURITY_APPARMOR_HASH`.

## Integration points
Policy loading and raw-data export code can use these declarations to attach hashes to profiles or raw load data. `lsm.c` exposes the global `aa_g_hash_policy` module parameter when hashing support is compiled in.

## Risks
Disabled hashing changes semantics by making missing hashes normal, so consumers must treat `NULL` or zero hash length as supported absence rather than failure. Enabled builds must ensure the profile pointer and serialized buffer lifetime are valid during calculation.

## Test/build signals
Compile both hash-enabled and hash-disabled configurations. Runtime signals include nonzero hash size and profile/raw policy hashes when enabled, and successful policy loading without hashes when disabled.
