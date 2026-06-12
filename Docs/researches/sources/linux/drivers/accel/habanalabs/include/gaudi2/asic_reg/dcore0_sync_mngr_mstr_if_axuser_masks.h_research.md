# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_mstr_if_axuser_masks.h

## Purpose
This header defines the field layout for the sync-manager master-interface AXUSER policy registers. It turns the raw AXUSER address bank into named ASID, MMU, ordering, snoop, protection, cache, lock, and override fields.

## Important APIs/Data Structures
The important symbols are the `*_SHIFT` and `*_MASK` constants for HBW read/write ASIDs and policy bits plus LBW coordinate, lock, reserved, and override fields. The split read/write subfields make this header slightly richer than the plain address-only AXUSER maps.

## Control Flow
There is no local execution path. Consumers use these fields while composing AXUSER register values for the sync-manager interface and while decoding readback during debug.

## Dependencies
The file has no includes. Its direct semantic dependency is `dcore0_sync_mngr_mstr_if_axuser_regs.h`, which supplies the register addresses that these masks describe.

## Integration Points
It integrates directly with `dcore0_sync_mngr_mstr_if_axuser_regs.h` and mirrors the AXUSER-policy role played by the other listed AXUSER register headers in the MME/QM/SBTE/WB blocks.

## Risks
The biggest risk is writing helpers that assume the simpler address-only AXUSER banks and forget that this file defines per-direction field slices. Incorrect bit packing here would taint every sync-manager transaction attribute.

## Test/Build Signals
Signals include unit-style packing checks, register readback that round-trips the encoded fields, and fabric traces confirming the intended AXUSER annotations on sync-manager traffic.

