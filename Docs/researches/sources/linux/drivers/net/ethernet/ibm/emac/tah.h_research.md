# Research: sources/linux/drivers/net/ethernet/ibm/emac/tah.h

## Purpose

`tah.h` declares the TAH register layout, state structure, control bits, and optional helper API for IBM EMAC checksum-assist hardware.

## Important APIs/Data Structures

- `struct tah_regs` maps revision, mode, status, and timestamp/status registers.
- `struct tah_instance` contains mapped registers, a mutex, user count, and owning platform device.
- `TAH_MR_*` constants encode reset, checksum verification, threshold selection, TX FIFO size, discard options, and interrupt generation.
- Public helpers cover init/exit, attach/detach, reset, and ethtool register dump support.

## Control Flow

When TAH support is enabled, `tah.c` implements the API. When disabled, the header provides no-op stubs and `tah_attach()` returns `-ENXIO`, allowing the core to compile but fail probe if hardware requires TAH.

## Dependencies

The header requires platform-device declarations and Linux integer types from including files. It is consumed by `core.h` and `core.c`.

## Integration Points

The EMAC core uses TAH declarations to attach phandle dependencies, reset the block during EMAC configuration, enable checksum-related netdev features, select TX status masks, and append TAH register dumps to ethtool output.

## Risks

Stub behavior must match core expectations for Kconfig-disabled builds. The mode bits are hardware-specific and hard-coded by `tah_reset()`. User counting is simple and depends on EMAC attach/detach balance.

## Test/Build Signals

Compile with `CONFIG_IBM_EMAC_TAH` enabled and disabled. Runtime validation includes successful TAH probe, EMAC checksum feature exposure, clean detach on remove, and correctly sized TAH ethtool register dumps.
