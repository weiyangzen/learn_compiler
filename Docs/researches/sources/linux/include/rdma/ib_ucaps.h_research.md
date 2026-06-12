# Research: sources/linux/include/rdma/ib_ucaps.h

## Purpose
`ib_ucaps.h` declares RDMA user capability management helpers. It models capability bits that can be represented by user-provided file descriptors and created or removed by kernel RDMA code.

## Important APIs/Data Structures
- `enum rdma_user_cap` currently defines MLX5 control capabilities for local control and other VHCA control, plus `RDMA_UCAP_MAX`.
- `UCAP_ENABLED(ucaps, type)` tests whether a capability bit is present.
- Public APIs are `ib_cleanup_ucaps()`, `ib_get_ucaps()`, `ib_create_ucap()`, and `ib_remove_ucap()`.
- When `CONFIG_INFINIBAND_USER_ACCESS` is disabled, create/remove become stubs and creation returns `-EOPNOTSUPP`.

## Control Flow
Kernel code creates capability handles for supported capability types. User paths pass file descriptors to `ib_get_ucaps()`, which returns an index mask of enabled capabilities. Cleanup removes global capability state during teardown.

## Dependencies
The header relies on basic integer types and `IS_ENABLED(CONFIG_INFINIBAND_USER_ACCESS)` configuration. It does not include heavy RDMA headers.

## Integration Points
This API integrates RDMA user access infrastructure with provider-specific control capabilities, currently named for MLX5 control paths.

## Risks
Capability bits are indexed by enum value, so bounds checking against `RDMA_UCAP_MAX` is important. FDs passed from user space must be validated by implementation code. Builds without user access support must correctly handle `-EOPNOTSUPP`.

## Test/Build Signals
Build signals include both enabled and disabled user-access configurations. Runtime signals include correct capability bit masks from FD arrays, cleanup without leaks, and expected unsupported-operation behavior when user access is not configured.
