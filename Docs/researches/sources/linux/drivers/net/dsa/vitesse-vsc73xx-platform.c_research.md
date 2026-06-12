# Research: sources/linux/drivers/net/dsa/vitesse-vsc73xx-platform.c

## Purpose

This file is the memory-mapped platform bus frontend for the shared VSC73xx DSA core. It maps the switch register window from a platform resource, encodes block/subblock/register addresses for the CPU-attached address bus, supplies big-endian read/write callbacks, and delegates switch lifecycle to `vsc73xx_probe/remove/shutdown`.

## Important APIs/Data Structures

- `struct vsc73xx_platform` stores the platform device, mapped base address, and embedded `struct vsc73xx` core state.
- `vsc73xx_make_addr()` encodes platform register offsets from block, subblock, and register fields.
- `vsc73xx_platform_read()` and `vsc73xx_platform_write()` validate addresses with `vsc73xx_is_addr_valid()` and access registers through `ioread32be()`/`iowrite32be()`.
- `vsc73xx_platform_probe()`, `vsc73xx_platform_remove()`, and `vsc73xx_platform_shutdown()` implement the platform driver lifecycle.
- `vsc73xx_platform_ops` is the transport callback table passed to the core.
- `vsc73xx_of_match` lists compatible strings for VSC7385, VSC7388, VSC7395, and VSC7398.

## Control Flow

- Probe allocates `struct vsc73xx_platform` with devres, stores it as platform driver data, initializes the embedded core object's `dev`, `priv`, and `ops` fields, maps resource 0, then calls `vsc73xx_probe()`.
- Register reads/writes from the core flow through `vsc73xx_platform_ops`, where invalid block/subblock combinations return `-EINVAL`.
- Remove calls `vsc73xx_remove()` if driver data exists.
- Shutdown calls `vsc73xx_shutdown()` and clears platform driver data.

## Dependencies

- Depends on Linux platform device, OF match, MMIO resource mapping, and big-endian I/O accessors.
- Depends on shared declarations in `vitesse-vsc73xx.h`, especially `struct vsc73xx`, `struct vsc73xx_ops`, and exported core lifecycle helpers.
- Uses the core's address validation so platform and SPI frontends enforce the same legal register map.

## Integration Points

- Device tree binding selects this frontend through one of the `vitesse,vsc73xx` compatible strings on a memory-mapped platform device.
- The shared core performs all DSA, VLAN, FDB, GPIO, MDIO, and phylink work after probe.
- Platform resource 0 must represent the switch register window in the addressing format expected by `vsc73xx_make_addr()`.

## Risks

- Address bitfield shifts and masks are frontend-specific; a wrong encoding targets the wrong hardware register even though the core request is valid.
- The switch defaults to big-endian register mode; using little-endian accessors would corrupt all register transfers.
- Probe reports `-ENXIO` for failed ioremap after logging, losing the original pointer error value.
- The OF compatible only identifies the family; detailed chip acceptance still happens in core detection.

## Test/Build Signals

- Build signal: depends on core exported symbols and platform driver infrastructure.
- Probe signal: resource mapping should succeed and core detection should log the concrete VSC chip.
- I/O signal: simple core reads such as mailbox and CHIPID must return sane values over MMIO.
- Shutdown/remove signal: DSA unregister and switch shutdown should run through the shared core without direct platform cleanup beyond devres.

