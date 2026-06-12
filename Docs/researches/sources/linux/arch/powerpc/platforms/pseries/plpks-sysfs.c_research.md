# Research: sources/linux/arch/powerpc/platforms/pseries/plpks-sysfs.c

## Purpose
This file exports read-only PLPKS configuration details under `/sys/firmware/plpks/config`. It gives user space a simple sysfs view of versioning, capacity, policies, and wrapping capabilities discovered by the PLPKS core.

## Important APIs/Data Structures
- `PLPKS_CONFIG_ATTR(...)`: macro that generates `show` callbacks backed by `plpks_get_*()` accessors.
- `config_attrs[]`: flat attribute array containing version, size, used-space, supported-policy, signed-update, and wrapping-feature files.
- `plpks_config_create_softlink()`: helper to create a `config` symlink from another kobject to the PLPKS config directory.

## Control Flow
`plpks_sysfs_init()` runs as a pseries subsystem initcall. It first checks `plpks_is_available()`, creates `/sys/firmware/plpks` and a `config` child kobject, and then installs one attribute group containing the generated read-only files. The show callbacks directly call exported PLPKS getters, so values like used space can refresh through the underlying core.

## Dependencies
It depends on the PLPKS core accessors defined in `plpks.c`, generic kobject/sysfs helpers, and `firmware_kobj`. Availability detection is delegated entirely to `plpks_is_available()`.

## Integration Points
The main integration point is sysfs. The `plpks_config_create_softlink()` helper allows other PLPKS-related subsystems to reference the central config directory instead of duplicating attributes.

## Risks
There is no teardown path because the registration is expected to live for system lifetime. Error handling covers failed kobject creation, but values remain only as accurate as the underlying PLPKS getters. The file is simple, but any getter with side effects or expensive refresh work will be visible as sysfs read latency.

## Test/Build Signals
The pseries subsystem initcall and successful presence of `/sys/firmware/plpks/config` are the key signals. Errors are logged with `pr_err()` on kobject or group-creation failure. No local tests exist; validation is a boot on a PLPKS-capable system and inspection of the generated sysfs files.
