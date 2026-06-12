# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_glbl_regs.h

## Purpose
This header is the large global address map for the DCORE0 sync manager. It includes interrupt and policy registers plus a substantial set of completion-queue base, status, and increment-mode windows for the SOB global block.

## Important APIs/Data Structures
The file exports 590 register addresses over 0x411E000 through 0x411E94C. The early region covers SEI masks/causes, ASID and privilege controls, and general global policy. The bulk of the file is a regular array-like map for completion queues, with long sequences of `CQ_BASE_ADDR_*` and `CQ_INC_MODE_*` entries that reveal a many-queue synchronization fabric.

## Control Flow
This address map drives sync-manager setup and observation: configure global policy, program many CQ base addresses, operate the queue machinery, and inspect interrupt or control registers as synchronization objects and completions flow through the block.

## Dependencies
There are no compile-time dependencies, but practical use strongly depends on `dcore0_sync_mngr_glbl_masks.h` for field packing and on the AXUSER/object-related headers for adjacent pieces of the same subsystem.

## Integration Points
The main integration points in the current list are `dcore0_sync_mngr_glbl_masks.h`, `dcore0_sync_mngr_mstr_if_axuser_regs.h`, `dcore0_sync_mngr_mstr_if_axuser_masks.h`, and `dcore0_sync_mngr_objs_masks.h`.

## Risks
The long, indexed CQ layout makes off-by-one queue selection a major risk. Global-policy mistakes can also affect every consumer of the sync manager, so version skew or incorrect queue base programming would have wide blast radius.

## Test/Build Signals
Good signals are CQ programming/readback, interrupt-cause handling, and synchronization stress tests that exercise multiple queue indices. Compilation alone is low value.

