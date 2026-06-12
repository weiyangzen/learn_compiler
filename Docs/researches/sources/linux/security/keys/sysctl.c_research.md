# Research: sources/linux/security/keys/sysctl.c

## Purpose
Registers `/proc/sys/kernel/keys` sysctl controls for key quota and garbage-collection tuning. It exposes mutable system-wide limits for ordinary and root-owned keys.

## Important APIs and Data Structures
- `key_sysctls[]` defines `maxkeys`, `maxbytes`, `root_maxkeys`, `root_maxbytes`, `gc_delay`, and conditionally `persistent_keyring_expiry`.
- Each entry uses `proc_dointvec_minmax` with explicit lower and upper bounds.
- `init_security_keys_sysctls()` calls `register_sysctl_init("kernel/keys", key_sysctls)`.

## Control Flow
During early init, `early_initcall(init_security_keys_sysctls)` registers the table. Userspace reads and writes the sysctl files, and the proc handler validates values against `SYSCTL_ZERO` or `SYSCTL_ONE` and `SYSCTL_INT_MAX`.

## Dependencies
Depends on global key-management variables declared through `internal.h`, `linux/key.h`, and sysctl registration support.

## Integration Points
Integrates key quota controls with procfs sysctl infrastructure. When `CONFIG_PERSISTENT_KEYRINGS` is enabled, it also exposes persistent keyring expiry configuration.

## Risks
Changing bounds can affect system-wide resource exhaustion behavior. The controls are mode `0644`, so policy relies on sysctl ownership and permissions. The backing variables must remain unsigned-sized to match `.maxlen`.

## Test/Build Signals
Build requires key management sysctl support. Runtime checks include existence of `/proc/sys/kernel/keys/*`, rejection of out-of-range writes, and propagation of quota changes into key allocation behavior.
