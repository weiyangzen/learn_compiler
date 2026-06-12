# Research: sources/linux/include/uapi/linux/limits.h

## Purpose
This header exports Linux filesystem and process-related size limits used by userspace and other UAPI headers.

## Important APIs/data structures
- Constants include `NR_OPEN`, `NGROUPS_MAX`, `ARG_MAX`, `LINK_MAX`, `MAX_CANON`, `MAX_INPUT`, `NAME_MAX`, `PATH_MAX`, `PIPE_BUF`, `XATTR_NAME_MAX`, `XATTR_SIZE_MAX`, `XATTR_LIST_MAX`, `RTSIG_MAX`, and `FILESIZEBITS`.
- There are no structs or functions; the ABI is the numeric macro values.

## Control flow
There is no runtime control flow. Consumers include the header and use the constants for validation, buffer sizing, and compatibility checks.

## Dependencies
The header is standalone behind its include guard.

## Integration points
It integrates with libc-visible limits, filesystem path/name handling, extended attributes, pipe atomicity, argument vector sizing, and signal-range assumptions.

## Risks
Changing numeric limits can break userspace buffer sizing and ABI expectations. `PATH_MAX` and similar constants are often misused as universal allocation sizes even when APIs can return longer or dynamic paths through other mechanisms.

## Test/build signals
Signals are primarily UAPI compile/export tests and consumers that assert known Linux limit values. Runtime signals come from filesystem and xattr tests that enforce name, list, and value bounds.
