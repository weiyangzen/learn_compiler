# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_sbte0_mstr_if_axuser_regs.h

## Purpose
This header defines AXUSER policy registers for the SBTE0 master interface attached to the MME path. It uses the same standard HBW/LBW transaction-attribute template as the other Gaudi2 master-interface AXUSER banks.

## Important APIs/Data Structures
Its 19 address macros span 0x40D1A80 through 0x40D1ACC and include HBW ASID/MMU/ordering/snoop/reduction/atomic/QoS/protection/cache fields, read/write override words, and LBW coordinate/lock/reserved/override controls.

## Control Flow
There is no local execution logic. The implied sequence is interface-policy programming during SBTE bring-up, after which the SBTE master emits traffic carrying the configured AXUSER attributes.

## Dependencies
There are no compile-time dependencies. Semantically the file depends on SBTE functional registers, represented within the current list only by the SBTE mask header.

## Integration Points
It integrates with `dcore0_mme_sbte0_masks.h` at the engine-family level and mirrors the AXUSER programming model used by the MME control, QM, WB, and sync-manager interfaces.

## Risks
The main risks are fabric-policy mismatches and copy/paste confusion with other AXUSER banks that share the exact same register layout but different base addresses.

## Test/Build Signals
Useful signals are memory-traffic traces and privilege/translation tests that confirm SBTE0 transactions carry the expected AXUSER metadata.

