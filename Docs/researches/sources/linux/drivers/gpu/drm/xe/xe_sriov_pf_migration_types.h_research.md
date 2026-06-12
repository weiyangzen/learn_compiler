# Research: sources/linux/drivers/gpu/drm/xe/xe_sriov_pf_migration_types.h

## Purpose
Defines SR-IOV PF migration state stored at device and per-VF scope.

## Important APIs/Data Structures
- `struct xe_sriov_pf_migration` stores the device-level disabled flag.
- `struct xe_sriov_migration_state` stores a waitqueue, mutex, pending packet, trailer packet, and descriptor packet for one VF.

## Control Flow
No functions are present; migration implementation initializes and mutates these fields during save/restore streams.

## Dependencies
Includes Linux types, mutex types, and waitqueue definitions.

## Integration Points
Embedded under PF per-VF state and used by packet and migration code.

## Risks
Packet pointers represent ownership; cleanup must free any outstanding descriptor, pending, or trailer packet. The mutex must protect concurrent access to mutable stream state.

## Test/Build Signals
Compiler coverage validates structure fields. Runtime validation is leak-free migration init/cleanup and serialized read/write behavior.
