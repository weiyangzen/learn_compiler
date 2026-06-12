# Research: sources/linux/security/apparmor/crypto.c

## Purpose

`crypto.c` provides SHA-256 hashing support for AppArmor policy and profile introspection. It lets loaded policy be compared against userspace-generated policy artifacts.

## Important APIs and Data Structures

- `aa_hash_size()` returns `SHA256_DIGEST_SIZE`.
- `aa_calc_hash(data, len)` allocates and returns a SHA-256 digest for an arbitrary data block.
- `aa_calc_profile_hash(profile, version, start, len)` hashes a little-endian policy version followed by raw profile data into `profile->hash` when policy hashing is enabled.
- `init_profile_hash()` logs that SHA-256 policy hashing is enabled after AppArmor initialization.

## Control Flow

Hashing functions allocate digest storage with `kzalloc()`, call the kernel SHA-256 helpers, and return either 0/a digest pointer or an error. `aa_calc_profile_hash()` exits early when `aa_g_hash_policy` is disabled; otherwise it initializes a streaming SHA-256 context, feeds the ABI version and profile bytes, and stores the final digest on the profile.

## Dependencies

The file depends on `<crypto/sha2.h>`, AppArmor globals from `include/apparmor.h`, `struct aa_profile`, and kernel memory allocation. It is built only when `CONFIG_SECURITY_APPARMOR_HASH` selects the required crypto library.

## Integration Points

Policy unpack/load code calls these helpers while creating profile and raw-policy metadata. `apparmorfs.c` reads `profile->hash` and rawdata hashes to expose `sha256` files when hashing is enabled.

## Risks

Hash availability depends on the runtime `aa_g_hash_policy` setting as well as Kconfig. Allocation failure must propagate during profile load. Including the policy version in the profile hash is part of the comparison contract; changing the input sequence changes all exposed hashes.

## Test and Build Signals

Signals include successful builds with `CONFIG_SECURITY_APPARMOR_HASH`, visible hash files when hashing is enabled, stable SHA-256 output for identical version/data input, no hash allocation when disabled, and correct policy-load error handling on allocation failure.
