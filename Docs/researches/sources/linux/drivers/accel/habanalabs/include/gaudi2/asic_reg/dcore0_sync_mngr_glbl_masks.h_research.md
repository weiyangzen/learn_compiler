# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_glbl_masks.h

## Purpose
This header defines bitfields for the DCORE0 sync-manager global register block. It names interrupt cause bits, ASID/security controls, CQ addressing fields, LBW access fields, and completion-queue increment mode bits for the global SOB manager.

## Important APIs/Data Structures
The key API is the set of `*_SHIFT` and `*_MASK` constants for SEI mask/cause bits, global address fields, LBW address/data registers, and CQ increment mode configuration. These constants are used to pack or unpack the much larger global register map.

## Control Flow
There is no local control flow. In consumers, these masks enable the control flow around sync-manager setup: configure completion queues and policy registers, service interrupt causes, and decode diagnostic reads from the global block.

## Dependencies
There are no include dependencies. The semantic dependency is on `dcore0_sync_mngr_glbl_regs.h`, which supplies the corresponding addresses for the fields named here.

## Integration Points
It integrates directly with `dcore0_sync_mngr_glbl_regs.h` and indirectly with the AXUSER and object-mask headers that govern related pieces of the sync-manager subsystem.

## Risks
A mask/header mismatch against the address map would corrupt every packed register value built from this file. The presence of both interrupt and addressing fields also means mistakes can look like either policy failures or spurious faults.

## Test/Build Signals
Useful signals are read/modify/write tests on the global sync-manager registers and interrupt-cause decoding checks. Compile-time value packing helpers are another modest signal.

