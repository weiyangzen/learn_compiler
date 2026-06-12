# Research: sources/linux/security/integrity/ima/ima_fs.c

## Purpose
This file implements IMA's securityfs interface for reading measurement lists, counters, violations, and loading or reading policy.

## Important APIs/data structures
- `ima_measurements_show()` emits binary measurement records.
- `ima_ascii_measurements_show()` emits human-readable measurement records.
- `ima_write_policy()` accepts policy text or a path to a policy file.
- `ima_open_policy()` and `ima_release_policy()` serialize and finalize policy updates.
- `ima_fs_init()` creates `/sys/kernel/security/integrity/ima` files and symlinks.
- `ima_canonical_fmt` controls little-endian canonical binary output.

## Control flow
Securityfs initialization creates per-TPM-algorithm ascii/binary measurement files, compatibility symlinks for SHA1 names, counters, violations, and a policy file. Measurement seq operations walk the append-only measurement list under RCU-safe assumptions. Policy writes are single-position, mutex-serialized, parse inline rules or read a policy file path, validate on release, then update or delete/reset policy state depending on configuration.

## Dependencies
The file depends on securityfs, seq_file, IMA queue/list state, template field show functions, policy parser/checker/update functions, kernel file reading for policy files, audit, and TPM/hash algorithm metadata.

## Integration points
Userspace reads attestation evidence through these files and updates policy through the policy file. `integrity_fs_init()` provides the parent directory. `ima_crypto.c` provides algorithm indices and digest sizes.

## Risks
Policy update state is global and serialized by `IMA_FS_BUSY`; invalid policy clears pending rules and keeps or restricts the policy file according to config. Binary output format depends on canonical/native format and template type, which verifiers must match.

## Test/build signals
Runtime signals include presence of `binary_runtime_measurements_*`, `ascii_runtime_measurements_*`, count, violations, and policy files. Tests should read both formats, load valid/invalid policies, and verify policy file permissions for `CONFIG_IMA_WRITE_POLICY` and `CONFIG_IMA_READ_POLICY`.
