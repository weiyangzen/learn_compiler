# Research: sources/linux/drivers/net/dsa/lantiq/lantiq_gswip.h

## Purpose
This header is the shared register and data-model contract for the GSWIP common library and its hardware-specific front ends. It defines GSWIP register offsets, bit fields, table identifiers, limits, hardware descriptors, runtime private state, and the common probe entry.

## Important APIs/Data Structures
- Register macros cover MDIO, MII, core reset/version, buffer management, PCE tables, VLAN control, MAC control, FDMA, SDMA, and table IDs.
- `GSWIP_VERSION_GE()` normalizes byte-swapped hardware version comparisons.
- `struct gswip_pce_microcode` stores four 16-bit words per parser microcode row.
- `struct gswip_hw_info` describes max ports, legal CPU ports, MII/PCDU register availability, 2.5G support, PCE microcode, tag protocol, and hardware-specific hooks.
- `struct gswip_gphy_fw` tracks one internal GPHY firmware/reset/clock record.
- `struct gswip_vlan` records software state for the limited hardware VLAN/FID table.
- `struct gswip_priv` is the shared runtime state passed through DSA.
- `gswip_probe_common()` registers the shared DSA switch.

## Control Flow
This file has no runtime control flow. It provides constants and structures used by `lantiq_gswip.c`, `mxl-gsw1xx.c`, and `lantiq_gswip_common.c` to coordinate probe and DSA operations.

## Dependencies
The header depends on bitfield helpers, clocks, mutexes, phylink, platform-device declarations, regmap, reset controls, byte-swap helpers, and DSA types. It assumes front ends provide initialized regmaps and a valid `struct gswip_hw_info`.

## Integration Points
Hardware wrappers fill `gswip_priv` and `gswip_hw_info`, while the common library consumes them for DSA setup, MDIO bus control, VLAN mapping, phylink, stats, and tag protocol selection. PCE microcode headers define arrays of `struct gswip_pce_microcode` included by hardware descriptors.

## Risks
Register constants encode hardware-specific layout, so mistakes can affect switch forwarding, VLAN, or PHY control globally. `GSWIP_MAX_PACKET_LENGTH` documents a practical RX lock-up limit below the theoretical maximum, making MTU changes sensitive. The VLAN state array has only 64 entries, matching hardware limits and creating possible `-ENOSPC` behavior.

## Test/Build Signals
Compilation of both GSWIP front ends and the common file validates the shared declarations. Runtime signals include correct version comparison, CPU-port validation, PCE microcode loading, VLAN table programming, and phylink behavior across supported interface modes.
