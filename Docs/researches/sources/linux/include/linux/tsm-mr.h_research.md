# Research: sources/linux/include/linux/tsm-mr.h

## Purpose
This header defines Trusted Security Module measurement-register metadata and sysfs attribute-group helpers for confidential-computing measurements.

## Important APIs/data structures
- `struct tsm_measurement_register` describes a measurement register index, hash algorithm, digest size, flags, and name.
- Register flags describe no-hash, writable, readable, live, and RTMR properties.
- `struct tsm_measurements` groups registers and provides refresh/write callbacks.
- `tsm_mr_create_attribute_group()` and `tsm_mr_free_attribute_group()` create and release sysfs-facing attribute groups.

## Control flow
A TSM provider describes its measurement registers, optionally refreshes live values, and exposes them through a generated attribute group. Writable registers route writes through the provider callback.

## Dependencies
The header includes crypto hash metadata and uses attribute-group types from the driver/sysfs core.

## Integration points
It integrates TSM device providers, sysfs measurement exposure, runtime measurement register updates, and confidential-computing attestation support.

## Risks
Flags must accurately describe register mutability and live behavior. Digest sizes must match hash algorithms. Write callbacks are security-sensitive because measurement registers can affect attestation evidence.

## Test/build signals
Signals include attribute group creation/free, readable register output with correct digest lengths, refresh callback execution, and write rejection or acceptance according to flags.
