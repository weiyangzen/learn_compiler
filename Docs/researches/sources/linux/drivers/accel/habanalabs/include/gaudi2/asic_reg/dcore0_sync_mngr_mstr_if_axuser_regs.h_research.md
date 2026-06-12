# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_mstr_if_axuser_regs.h

## Purpose
This header maps the sync-manager master-interface AXUSER register bank. It controls how the sync manager tags outgoing HBW and LBW transactions with address-space, ordering, protection, cache, and override metadata.

## Important APIs/Data Structures
Its 19 register macros cover the standard AXUSER address set across 0x411FA80 through 0x411FACC: HBW ASID/MMU/ordering/snoop/reduction/atomic/QoS/protection/cache fields, write/read override pairs, then LBW coordinate/lock/reserved/override registers.

## Control Flow
The header itself has no code path. The intended flow is to program these policy registers during sync-manager initialization so later CQ/object-related traffic uses the proper AXUSER attributes.

## Dependencies
No direct includes exist. Operationally the file depends on the sync-manager global and object machinery that will emit traffic after this policy bank is initialized.

## Integration Points
It integrates directly with `dcore0_sync_mngr_mstr_if_axuser_masks.h` and conceptually with `dcore0_sync_mngr_glbl_regs.h` and `dcore0_sync_mngr_objs_masks.h`.

## Risks
The main risks are the familiar AXUSER ones: bad ASIDs, protection mismatches, or cache overrides that only surface under real traffic. Base-address confusion with the other AXUSER banks is another maintenance hazard.

## Test/Build Signals
Runtime validation comes from observing sync-manager traffic annotations and from permission/translation tests. Build validation is limited to symbol availability.

