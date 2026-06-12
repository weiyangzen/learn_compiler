# Research: sources/linux/drivers/md/dm-vdo/indexer/config.c

## Purpose
`config.c` creates, serializes, deserializes, validates, and logs UDS index configurations. It converts user parameters such as memory size, sparse mode, zone count, read threads, nonce, device, offset, and size into an `uds_configuration` with a derived `index_geometry`.

## Important APIs/Data Structures
- Magic/version constants identify persisted configuration records: `ALBIC`, `06.02`, and `08.02`.
- `uds_make_configuration()` derives geometry and runtime thread counts from `struct uds_parameters`.
- `uds_validate_config_contents()` reads persisted config data and checks it against the supplied runtime config.
- `uds_write_config_contents()` writes versioned little-endian configuration data, including remapping fields for newer versions.
- `uds_free_configuration()` and `uds_log_configuration()` manage and report configuration state.

## Control Flow
Validation verifies the magic, reads the version, decodes the common 6.02 fields, optionally reads 8.02 remapping fields, then calls `are_matching_configurations()` to compare saved and user-provided values. Writing emits the magic, chooses 8.02 for version >= 4 and 6.02 otherwise, encodes common fields, optionally appends remapping fields, and writes the buffer. Configuration creation computes memory-dependent chapter/page counts, allocates the config, creates geometry, normalizes concurrency values, and copies remaining user parameters.

## Dependencies
The file depends on logging, allocation, numeric endian helpers, string utilities, thread utilities, geometry creation, buffered reader/writer APIs, and UDS status codes.

## Integration Points
This is the persistent compatibility checkpoint for UDS index loading. `geometry.c` supplies derived layout fields; `config.h` defines the runtime and on-disk structures. Higher-level index open/create paths use these APIs to reject mismatched or unsupported saved indexes.

## Risks
- Configuration mismatch returns `UDS_NO_INDEX`, which can be interpreted by callers as absence rather than incompatibility if logs are ignored.
- Version 6.02 lacks remapping fields; validation intentionally zeroes user geometry remapping for that path.
- Memory-size encoding includes special reduced forms; invalid values return `-EINVAL` rather than a UDS-positive status.
- Zone count defaults to half online CPUs and caps at `MAX_ZONES`, which affects index concurrency and saved/load distribution.

## Test/Build Signals
Tests should cover every memory-size bucket, sparse and non-sparse geometry, reduced geometry, version 6.02/8.02 read-write round trips, unsupported version rejection, mismatch diagnostics, and zone/read-thread normalization. Build signals include correct packed struct sizes and endian helper use.
