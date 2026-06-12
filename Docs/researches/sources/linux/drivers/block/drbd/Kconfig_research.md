# Research: sources/linux/drivers/block/drbd/Kconfig

## Purpose
This `Kconfig` file defines the DRBD block driver’s user-visible configuration knobs. It controls whether the Distributed Replicated Block Device core is built and whether fault injection support is included.

## Important APIs/data structures
- `config BLK_DEV_DRBD` is the primary tristate symbol for the DRBD driver.
- `config DRBD_FAULT_INJECTION` is an optional boolean subfeature for simulating I/O and allocation failures.
- Dependency and select metadata are the important “APIs” here: `depends on PROC_FS && INET`, `select LRU_CACHE`, and `select CRC32`.

## Control flow
- Kconfig evaluation first emits a comment if `PROC_FS` or `INET` is disabled, explaining why DRBD cannot be enabled.
- If prerequisites are met, `BLK_DEV_DRBD` becomes selectable as built-in or module.
- Enabling `BLK_DEV_DRBD` exposes the longer help text that documents the replication model, primary/secondary roles, dual-primary mode, and external cluster-manager expectations.
- `DRBD_FAULT_INJECTION` becomes visible only when the main symbol is enabled. Its help text documents the sysfs parameter interface used at runtime to inject specific failure classes.

## Dependencies
- Hard prerequisites: `PROC_FS` and `INET`.
- Automatically selected support libraries: `LRU_CACHE` and `CRC32`.
- Operationally implied but not selected here: authentication support depends on users also enabling `CRYPTO_HMAC` and a hash implementation.

## Integration points
- The `BLK_DEV_DRBD` symbol drives inclusion of the DRBD object list in the companion `Makefile`.
- The fault-injection symbol integrates with runtime module parameters under `/sys/module/drbd/parameters/`, allowing failure-mode testing without code changes.
- The help text positions DRBD within HA clustering stacks, so this config entry is also the handoff point to userspace orchestration such as heartbeat or cluster filesystems.

## Risks
- Misconfiguration is easy if networking or procfs support is missing; the file mitigates that with the explicit disabled comment.
- `select CRC32` and `select LRU_CACHE` encode implementation assumptions that downstream refactors must preserve.
- Fault injection is powerful and can intentionally destabilize replicated volumes if enabled in production-like environments.

## Test/build signals
- Build signal is the presence of `BLK_DEV_DRBD` as a tristate, which maps directly to `obj-$(CONFIG_BLK_DEV_DRBD)` in the Makefile.
- The `DRBD_FAULT_INJECTION` help text documents concrete sysfs commands, which is a strong signal that fault-path testing is expected and supported.
- No checklist-like status appears here; the file is purely declarative configuration metadata.
