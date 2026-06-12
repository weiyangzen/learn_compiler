# Research: sources/linux/security/apparmor/Kconfig

## Purpose

`security/apparmor/Kconfig` defines the build-time configuration for the AppArmor LSM, including debug support, policy introspection, profile hash exposure, raw binary policy export, load verification, and KUnit tests.

## Important APIs and Data Structures

- `SECURITY_APPARMOR` enables AppArmor and selects `AUDIT`, `SECURITY_PATH`, `SECURITYFS`, and `SECURITY_NETWORK`.
- Debug options are `SECURITY_APPARMOR_DEBUG`, `SECURITY_APPARMOR_DEBUG_ASSERTS`, and `SECURITY_APPARMOR_DEBUG_MESSAGES`.
- Introspection/export options are `SECURITY_APPARMOR_INTROSPECT_POLICY`, `SECURITY_APPARMOR_HASH`, `SECURITY_APPARMOR_HASH_DEFAULT`, and `SECURITY_APPARMOR_EXPORT_BINARY`.
- Load validation is controlled by `SECURITY_APPARMOR_PARANOID_LOAD`.
- `SECURITY_APPARMOR_KUNIT_TEST` builds AppArmor policy unpack KUnit tests.

## Control Flow

Kconfig exposes AppArmor only when the generic security framework and networking are available. Selecting AppArmor automatically enables dependent hook families and securityfs. Optional subfeatures are then gated by AppArmor and, for hash/export support, select crypto or zstd compression libraries.

## Dependencies

Dependencies include `SECURITY`, `NET`, `AUDIT`, `SECURITY_PATH`, `SECURITYFS`, `SECURITY_NETWORK`, `CRYPTO_LIB_SHA256`, `ZSTD_COMPRESS`, `ZSTD_DECOMPRESS`, and `KUNIT`.

## Integration Points

The symbols drive `security/apparmor/Makefile` and runtime globals declared in `include/apparmor.h`. Hash and binary-export settings affect `crypto.c` and apparmorfs raw policy introspection. KUnit selection builds `policy_unpack_test.o`.

## Risks

Disabling introspection or export can reduce memory and load overhead but may break userspace tooling, checkpoint/restore, or policy verification workflows. Disabling paranoid load verification is explicitly risky unless policy is immutable and independently integrity-checked. Debug messages/asserts can change logging volume and timing.

## Test and Build Signals

Signals include AppArmor appearing in `CONFIG_LSM` and registering at boot, securityfs AppArmor files appearing when enabled, hash/raw data files following their Kconfig gates, and KUnit policy unpack tests building/running when `SECURITY_APPARMOR_KUNIT_TEST` is selected.
