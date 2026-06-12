# Research: sources/linux/tools/testing/selftests/kvm/include/arm64/gic_v3_its.h

## Purpose
This header declares guest-side helper functions for initializing a GICv3 ITS and sending basic ITS commands used by KVM selftests.

## Important APIs/Data Structures
- `its_init()` configures collection table, device table, and command queue locations and sizes.
- `its_send_mapd_cmd()`, `its_send_mapc_cmd()`, and `its_send_mapti_cmd()` build device, collection, and event-to-INTID mappings.
- `its_send_invall_cmd()` invalidates a collection, and `its_send_sync_cmd()` synchronizes command processing for a vCPU.

## Control Flow
The header contains declarations only. Callers are expected to allocate tables, map the command queue, call `its_init()`, issue mapping/invalidation commands, and then synchronize command completion.

## Dependencies
It includes `<linux/sizes.h>` and uses `gpa_t`, `u32`, `size_t`, and `bool` from the selftest environment.

## Integration Points
`vgic_lpi_stress.c` uses this header to set up ITS mappings for generated LPIs before host `KVM_SIGNAL_MSI` calls. The declarations form the bridge between guest ITS command construction and host VGIC ITS emulation.

## Risks
The declarations expose low-level command construction; callers must provide correctly sized and aligned tables and command queue mappings. Invalid mappings can make host MSI signaling fail or route LPIs incorrectly.

## Test/Build Signals
Build success requires matching function definitions linked into arm64 KVM selftests. Runtime signals come from ITS-using tests, especially successful `KVM_SIGNAL_MSI` delivery after mapping commands.
