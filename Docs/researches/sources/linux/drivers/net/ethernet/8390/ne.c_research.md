# Research: sources/linux/drivers/net/ethernet/8390/ne.c

## Purpose

`ne.c` is the ISA/ISAPnP/platform NE1000/NE2000 programmed-I/O driver for NS8390-compatible Ethernet cards. It detects classic NE*000 and known clones, reads the station address PROM, chooses 8-bit or 16-bit operation, wires NE-style remote-DMA transfers into the 8390 core, and supports legacy boot/module probing.

## Important APIs and Data Structures

- Module arrays `io[]`, `irq[]`, and `bad[]` describe up to `MAX_NE_CARDS` ISA-style devices.
- `isapnp_clone_list` enumerates ISAPnP-compatible NE2000 clones.
- `bad_clone_list` recognizes known clone MAC prefixes when the NE signature is invalid.
- `pdev_ne[]` tracks generated platform devices for module and legacy init flows.
- `ne_reset_8390()`, `ne_get_8390_hdr()`, `ne_block_input()`, and `ne_block_output()` are the hardware callbacks used by the 8390 core.
- `ne_driver` is a platform driver with probe/remove and optional PM callbacks.

## Control Flow

`ne_init()` optionally creates platform devices for module parameters, probes via `platform_driver_probe()`, and unregisters unused generated devices. `ne_drv_probe()` allocates an `alloc_eip_netdev()` netdev, takes base/IRQ from platform resources or module arrays, and calls `do_ne_probe()`. Probing checks a user-supplied base address, then ISAPnP, and finally optional ISA port-list autoprobe on built-in ISA configurations.

`ne_probe1()` reserves the I/O region, verifies an 8390-like register set, resets the card, programs a PROM-read sequence, reads 32 bytes from the dataport, detects word width and signature/clone type, detects or fixes IRQ, requests the IRQ, installs MAC address and 8390 page/callback state, initializes the core stopped, registers the netdev, and reports the found card. Runtime open/close and TX/RX behavior are provided by the `eip_*` 8390 wrapper operations selected through `eip_netdev_ops`.

Packet callbacks use NE remote DMA through I/O ports. Header and RX paths set remote count/source and read with `insb`/`insw`; TX writes with `outsb`/`outsw`, waits for `ENISR_RDC`, and resets/reinitializes on timeout. Remove unregisters the netdev, detaches any PnP device, frees IRQ, releases I/O ports, and frees the netdev.

## Dependencies

The file depends on netdevice/etherdevice, platform-device, ISAPnP, legacy boot setup from `<net/Space.h>`, I/O port APIs, IRQ probing, jiffies/delay, and `8390.h`. It uses `alloc_eip_netdev()`, `eip_netdev_ops`, `eip_interrupt`, and `NS8390p_init()` from the 8390 support layer selected by this build.

## Integration Points

- Platform devices named `ne` bind through `ne_driver`; module init can synthesize those devices.
- ISAPnP devices are discovered and attached inside the driver rather than by a separate PnP driver table.
- Legacy `ne_probe(int unit)` supports non-module legacy netdev initialization when enabled.
- The network stack enters through the 8390-provided `eip_netdev_ops`.

## Risks

- ISA autoprobing and IRQ probing are inherently risky and are intentionally limited; module users are expected to provide I/O bases.
- Bad clone support can intentionally accept invalid signatures when configured, increasing the chance of false positives at an I/O address.
- PnP device state is stored through `ei_status.priv`, so cleanup and PM paths assume one active device context.
- Remote DMA transfer depends on careful `dmaing` state; conflicts only log and return.
- The inspected source includes repeated lines such as duplicated returns/assignments, which are maintenance and potential build-quality signals.

## Test and Build Signals

Build coverage should include module parameter parsing, platform-device probing, and optional ISAPnP/legacy configurations. Probe tests need valid and invalid I/O bases, NE1000 byte mode, NE2000 word mode, known bad clones, IRQ autodetection/fixup from IRQ 2 to 9, and PnP attach/detach. Runtime tests should cover open/close, RX/TX through byte and word dataport paths, odd-length transfers, Tx RDC timeout recovery, suspend/resume, and cleanup after failed register_netdev or IRQ request.
