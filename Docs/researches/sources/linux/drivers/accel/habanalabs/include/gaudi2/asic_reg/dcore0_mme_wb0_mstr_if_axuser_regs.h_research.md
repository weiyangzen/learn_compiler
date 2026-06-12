# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_wb0_mstr_if_axuser_regs.h

## Purpose
This header defines AXUSER configuration for the WB0 master interface in the MME subsystem. It exposes the same common transaction-policy template seen across the Gaudi2 fabric-facing blocks.

## Important APIs/Data Structures
The 19 register macros at 0x40F9A80 through 0x40F9ACC cover HBW ASID/MMU/ordering/snoop/reduction/atomic/QoS/protection/cache settings, read/write override pairs, and LBW coordinate/lock/reserved/override controls.

## Control Flow
There is no logic in the header. Software programs these registers before WB0 traffic is issued so downstream writes and reads carry the intended fabric attributes.

## Dependencies
The file is syntactically standalone. Its semantic dependency is the WB datapath that actually emits traffic; that datapath is not further described in the listed sources, so this header mostly documents interface policy state.

## Integration Points
It integrates conceptually with the other listed AXUSER banks, especially `dcore0_mme_sbte0_mstr_if_axuser_regs.h` and `dcore0_mme_ctrl_lo_mme_axuser_regs.h`, which share the same field layout.

## Risks
The risk profile is the same as the other AXUSER banks: incorrect ASID/protection/cache settings and accidental reuse of helpers with the wrong base address.

## Test/Build Signals
Practical validation comes from observing WB0-originated traffic attributes and from error-path testing around protection or translation. Compilation only proves the register names exist.

