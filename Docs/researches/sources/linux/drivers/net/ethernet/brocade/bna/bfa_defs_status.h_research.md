# Research: sources/linux/drivers/net/ethernet/brocade/bna/bfa_defs_status.h

## Purpose
`bfa_defs_status.h` defines shared BFA status codes. These values are used across IOC, CEE, flash, adapter-management, and network-driver paths to report success, failure, validation errors, unsupported operations, busy state, link state, firmware/flash problems, and management-specific failures.

## Important APIs/data structures
- `enum bfa_status` assigns numeric status codes from `BFA_STATUS_OK` through `BFA_STATUS_MAX`.
- Frequently used statuses in this subset include `BFA_STATUS_OK`, `BFA_STATUS_FAILED`, `BFA_STATUS_EINVAL`, `BFA_STATUS_ENOMEM`, `BFA_STATUS_DEVBUSY`, `BFA_STATUS_IOC_FAILURE`, `BFA_STATUS_IOC_NON_OP`, `BFA_STATUS_FLASH_BAD_LEN`, and `BFA_STATUS_ENOFSAVE`.
- `enum bfa_eproto_status` captures protocol-specific response errors.

## Control flow
The file is declarative. Runtime functions return these enum values synchronously or pass them to callbacks. State-machine and mailbox code use them to distinguish immediate validation errors from asynchronous firmware completion status.

## Dependencies
The header is self-contained and only requires C enum support. Consumers include BFA/BNA headers and C files that need common status reporting.

## Integration points
`bfa_cee.c` returns and callbacks with IOC failure, busy, and OK statuses. `bfa_ioc.c` uses the same enum for IOC boot, flash reads/writes, firmware compatibility, debug-save retrieval, and public API outcomes. The values may also be surfaced through ethtool/debugfs or management paths.

## Risks
Numeric values form a cross-module and likely firmware/user-tool contract; reordering or renumbering can break status interpretation. The note says comments can be auto-generated into error messages and only single-line comments are supported, so comment format changes may affect tooling outside the C compiler.

## Test/build signals
Build signals are successful inclusion in all BFA modules. Runtime signals include correct propagation of busy, invalid-length, IOC non-operational, IOC failure, and OK statuses through public APIs and callbacks.
