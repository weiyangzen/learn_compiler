# Research: sources/linux/drivers/net/pcs/pcs-rzn1-miic.c

## Purpose
This file implements the Renesas RZ/N1, RZ/N2H, and RZ/T2H MII converter PCS driver, including platform probing, device-tree mode matching, and per-port phylink PCS creation.

## Important APIs/Data Structures
- `struct miic` stores MMIO base, device, lock, resets, OF data, and PHY_LINK configuration.
- `struct miic_of_data` describes SoC-specific match tables, converter counts, reset ids, register-write protection, and type.
- `struct miic_port` wraps a per-port `phylink_pcs`.
- Exported `miic_create()` and `miic_destroy()` provide per-port PCS instances to MAC drivers.
- `miic_phylink_ops` implements config, link-up, and pre-init.

## Control Flow
Probe parses DT converter assignments, matches them against SoC mode tables, maps MMIO, deasserts resets, enables runtime PM, initializes hardware mode, writes PHY_LINK polarity configuration, and only then publishes driver data for consumers. `miic_create()` finds the parent platform device, validates the requested port, creates a device link, allocates a port wrapper, and advertises MII/RMII/RGMII support. Phylink config sets converter mode and initial speed, pre-init can force RMII to start RX clock, and link-up updates speed/duplex.

## Dependencies
It depends on OF, platform devices, PM runtime, resets, phylink, DT binding constants, and MMIO register access.

## Integration Points
Renesas MAC nodes reference child PCS nodes; MAC drivers call `miic_create()` to obtain a phylink PCS. The platform driver owns global converter mode and reset/power setup.

## Risks
DT mode matching is strict and SoC-specific; invalid converter assignments fail probe. Register write protection differs between RZ/N1 and RZ/T2H. The source snapshot includes an apparent stray brace and a flawed-looking `memset()` size for dynamic DT arrays, so compile and runtime validation are especially important.

## Test/Build Signals
Signals include OF match for both compatible strings, reset deassert/assert, valid/invalid DT mode tables, per-port create/destroy, RMII/MII/RGMII config, RX-clock pre-init, link-up speed/duplex writes, and module platform-driver binding.
