# Research: sources/linux/drivers/net/ethernet/ibm/emac/zmii.h

## Purpose

`zmii.h` declares the ZMII bridge register/state structures and optional API used by the IBM EMAC core.

## Important APIs/Data Structures

- `struct zmii_regs` models FER, SSR, and SMIIRS registers.
- `struct zmii_instance` stores mapped registers, a mutex, selected bridge mode, user count, firmware FER snapshot, and platform device.
- Public helpers cover driver init/exit, attach/detach, MDIO selection, speed updates, and ethtool register dump support.

## Control Flow

The header supplies real prototypes when `CONFIG_IBM_EMAC_ZMII` is enabled. Otherwise, it supplies stubs where init/exit and most helpers are no-ops, register dump length is zero, and attach fails with `-ENXIO`.

## Dependencies

It depends on platform-device and PHY interface types from including files. The implementation uses OF/platform and MMIO APIs.

## Integration Points

`core.c` uses this API for device-tree bridge dependencies, mode negotiation, shared MDIO routing, link-speed programming, detach cleanup, and ethtool register composition.

## Risks

Kconfig-disabled stubs let the driver compile but reject hardware requiring ZMII. `struct zmii_instance.mode` is bridge-global, so multiport users must agree on mode. `fer_save` influences autodetection and therefore depends on firmware's initial register programming.

## Test/Build Signals

Build with ZMII enabled and disabled to check both real and stub paths. Runtime validation includes successful attach, selected mode propagation to EMAC PHY setup, balanced MDIO get/put behavior, speed changes, and correctly sized ethtool dumps.
