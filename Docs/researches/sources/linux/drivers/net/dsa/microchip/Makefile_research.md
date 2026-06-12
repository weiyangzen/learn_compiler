# Research: sources/linux/drivers/net/dsa/microchip/Makefile

## Purpose
This Makefile composes the Microchip KSZ DSA driver objects from Kconfig selections.

## Important APIs/Data Structures
- `obj-$(CONFIG_NET_DSA_MICROCHIP_KSZ_COMMON) += ksz_switch.o` builds the shared composite object.
- `ksz_switch-objs` includes `ksz_common.o`, `ksz_dcb.o`, `ksz9477.o`, ACL/flower support, `ksz8.o`, and `lan937x_main.o`.
- `ksz_ptp.o` is conditionally added when `CONFIG_NET_DSA_MICROCHIP_KSZ_PTP` is set.
- Separate objects are built for I2C, SPI, and KSZ8863 SMI bus front ends.

## Control Flow
There is no runtime control flow. This file decides which compilation units are linked into the driver objects.

## Dependencies
It depends on the Kconfig symbols defined in the same directory. The common object aggregates multiple chip-family implementations, while bus-specific front ends remain separate objects selected by bus options.

## Integration Points
The Makefile is the build-time integration point for the KSZ8 implementation in `ksz8.c`, the common registration layer, higher-end chip support, optional PTP, and transport-specific wrappers such as `ksz8863_smi.o`.

## Risks
The composite `ksz_switch.o` must contain every chip-family source referenced by `ksz_common` chip tables. Conditional PTP inclusion must match the code's symbol references. Adding new KSZ families or bus front ends requires updating this file and Kconfig together.

## Test/Build Signals
Expected build signals are that enabling `NET_DSA_MICROCHIP_KSZ_COMMON` compiles `ksz8.o` into `ksz_switch.o`, and enabling `NET_DSA_MICROCHIP_KSZ8863_SMI` also compiles `ksz8863_smi.o`. PTP builds should include `ksz_ptp.o` only under the PTP option.
