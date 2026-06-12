# Research: sources/linux/arch/arm/xen/grant-table.c

## Purpose
This file provides the ARM-specific grant-table hooks required by generic Xen code, but most mapping features are effectively unimplemented on this architecture path.

## Important APIs/data structures
- `arch_gnttab_map_shared()`
- `arch_gnttab_unmap()`
- `arch_gnttab_map_status()`
- `arch_gnttab_init()`

## Control flow
- Shared grant-table mapping requests return `-ENOSYS`.
- Status-frame mapping requests return `-ENOSYS`.
- Unmap is a no-op.
- Initialization returns success without additional setup.

## Dependencies
- Generic Xen grant-table interfaces and ARM Xen build inclusion.

## Integration points
- Satisfies architecture hook requirements from the generic Xen grant-table core.

## Risks
- The primary risk is feature incompleteness: callers must tolerate `-ENOSYS` for shared/status mapping on ARM.
- Silent no-op unmap behavior is only safe if higher layers understand this backend’s limitations.

## Test/build signals
- Build signal is simply successful linkage against expected Xen grant-table symbols.
- Runtime signal is that unsupported paths fail cleanly rather than partially mapping state.
