# Research: sources/linux/security/apparmor/include/sig_names.h

## Purpose
This header provides static mappings from architecture signal numbers to AppArmor internal signal IDs and from internal IDs to audit-friendly names.

## Important APIs/data structures
`sig_map[MAXMAPPED_SIG]` maps Linux signal constants to stable internal IDs, including aliases and architecture-conditional signals such as `SIGSTKFLT`, `SIGSYS`, `SIGEMT`, `SIGLOST`, and `SIGUNUSED`. `sig_names[MAXMAPPED_SIGNAME]` maps internal IDs to lowercase policy/audit names and reserves the final entry for existence tests.

## Control flow
The header contains static table initialization only. The implementation in `ipc.c` indexes `sig_map` for non-real-time signals and indexes `sig_names` when formatting audit records.

## Dependencies
It includes Linux signal definitions and AppArmor `signal.h` constants for table sizes and real-time signal base handling.

## Integration points
`ipc.c` includes this header to implement `map_signal_num()` and `audit_signal_cb()`. `task.h` exposes `AA_SFS_SIG_MASK`, which mirrors the names userspace sees for signal mediation.

## Risks
Architecture-conditional entries must remain within `MAXMAPPED_SIG`. Signal aliases must map to the intended shared internal IDs, or policy may behave differently across architectures. `sig_names` order must match post-map IDs.

## Test/build signals
Build signals include successful compilation on architectures with different optional signal defines. Runtime signals include correct audit output for standard, unknown, existence-test, and real-time signals.
