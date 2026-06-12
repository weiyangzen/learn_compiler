# Research: sources/linux/drivers/net/dsa/b53/b53_mmap.c

## Purpose
This file implements the memory-mapped register access backend for B53 switches, mainly for BCM63xx-style integrated switches. It maps switch registers, supplies endian-aware MMIO read/write operations, optionally controls integrated EPHY/GPHY power through a syscon regmap, parses OF port masks, and registers the common B53 DSA switch.

## Important APIs/data structures
`struct b53_mmap_priv` stores the mapped switch register base, optional GPIO/syscon regmap, PHY power description, and a runtime mask of enabled PHYs. `struct b53_phy_info` describes EPHY/GPHY masks and bit offsets for BCM6318/6368/63268-like controllers. `b53_mmap_ops` implements the common `b53_io_ops`, including PHY enable/disable hooks. Platform data (`struct b53_platform_data`) carries register base, chip ID, enabled ports, and endian mode.

## Control flow
OF probe maps resource 0, allocates platform data, obtains chip ID from match data, reads `big-endian`, and builds the enabled port mask from child `ports` nodes. Main probe resolves platform data, allocates private state, stores the register base, optionally finds `brcm,gpio-ctrl` and assigns a PHY power descriptor, allocates the common B53 device, attaches platform data, and calls `b53_switch_register`. Register access computes `(page << 8) + reg`, checks natural alignment for 16/32/64-bit accesses, and uses big-endian I/O helpers when requested. PHY enable/disable updates syscon bits and `phys_enabled`.

## Dependencies
The backend depends on platform device resources, OF parsing, `devm_platform_ioremap_resource`, MMIO accessors, `regmap_update_bits`, syscon phandles, platform data, and common B53 APIs.

## Integration points
It binds OF compatibles for BCM3384, BCM6318, BCM6328, BCM6362, BCM6368, BCM63268, and generic BCM63xx switch variants. Its PHY hooks are invoked by common B53 port enable/disable paths. The common driver supplies all DSA operations once the backend has provided register access and chip data.

## Risks
Alignment checks return `-EINVAL` for odd or non-word register offsets; callers must use the proper access width for each register. 48-bit accesses have special handling depending on 32-bit alignment and endian mode, making them a sensitive path for MIB/ARL data. Missing `ports` child nodes cause OF probe failure. PHY power sequencing depends on correct syscon masks and offsets for the SoC variant.

## Test/build signals
Build signals require `HAS_IOMEM`, platform, regmap/syscon, and B53. Runtime signals include successful resource mapping, correct enabled port mask from DT, common switch detection/registration, register reads with the selected endian mode, and PHY power bits changing as ports are enabled or disabled.
