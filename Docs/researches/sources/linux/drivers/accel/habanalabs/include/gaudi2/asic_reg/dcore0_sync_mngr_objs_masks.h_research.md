# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_objs_masks.h

## Purpose
This header defines bitfields for sync-manager objects rather than the global block. It names fields for SOB object values, increment and trace flags, monitor configuration/status, and security/privacy vectors.

## Important APIs/Data Structures
The API surface is the set of `*_SHIFT` and `*_MASK` constants for SOB object values, long-SOB and trace-evict flags, monitor compare/status fields, and `SM_SEC` or `SM_PRIV` vector fields. These macros describe how software encodes synchronization objects and monitor behavior into the object register space.

## Control Flow
There is no local control flow, but this header is central to synchronization control flow elsewhere: software programs SOB values and monitor conditions, then reads status fields to determine when dependencies or security conditions have been satisfied.

## Dependencies
The header has no C includes. Within the listed sources it depends semantically on the sync-manager global and AXUSER headers, since object operations occur inside the same subsystem even though the object address map itself is not part of this work item.

## Integration Points
Its integration points are `dcore0_sync_mngr_glbl_regs.h`, `dcore0_sync_mngr_glbl_masks.h`, and `dcore0_sync_mngr_mstr_if_axuser_regs.h` at the subsystem level.

## Risks
Because object state is usually synchronization-critical, any bitfield mistake can create deadlocks, premature wakeups, or incorrect privilege filtering. The absence of the corresponding object address header in this source subset also makes accidental mispairing more likely.

## Test/Build Signals
Useful signals are synchronization-object programming tests, monitor-trigger tests, and readback that confirms packed SOB or monitor fields decode correctly. Compile-time checks alone are weak.

