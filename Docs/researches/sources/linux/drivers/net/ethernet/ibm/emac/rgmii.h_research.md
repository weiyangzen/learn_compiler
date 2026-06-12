# Research: sources/linux/drivers/net/ethernet/ibm/emac/rgmii.h

## Purpose

`rgmii.h` declares the RGMII bridge register/state structures and the optional API used by the EMAC core.

## Important APIs/Data Structures

- `RGMII_STANDARD` and `RGMII_AXON` name bridge variants.
- `struct rgmii_regs` models the function-enable and speed-select registers.
- `struct rgmii_instance` stores mapped registers, bridge flags, a mutex, user count, and platform device.
- `EMAC_RGMII_FLAG_HAS_MDIO` marks bridges that can route MDIO.
- Public helpers cover init/exit, attach/detach, MDIO select/release, speed programming, and ethtool register dump length/data.

## Control Flow

With `CONFIG_IBM_EMAC_RGMII`, the functions are implemented by `rgmii.c`. Without it, init/exit become no-ops, attach fails with `-ENXIO`, and other calls become harmless stubs so the core can compile conditionally.

## Dependencies

The declarations rely on `struct platform_device`, `u32`, and configuration from the surrounding EMAC build. The C implementation includes OF and MMIO support.

## Integration Points

`core.c` uses this header to attach RGMII devices referenced by device tree, select MDIO routes during EMAC STACR transactions, update speed on link changes, and append RGMII register dumps to ethtool output.

## Risks

The stub API allows builds without RGMII support, but a device tree requiring RGMII will fail probe. The shared `users` count and MDIO lock require balanced attach/detach and get/put calls. Register layout is small but hardware-specific.

## Test/Build Signals

Build both with and without `CONFIG_IBM_EMAC_RGMII` to exercise real and stub paths. Runtime validation includes successful EMAC probe with an RGMII phandle, bridge attach logs, MDIO transactions, speed changes, and ethtool component sizing.
