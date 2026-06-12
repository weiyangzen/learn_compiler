# Research: sources/linux/drivers/net/dsa/realtek/rtl8366rb.c

## Purpose
This file is the chip-specific DSA driver for the Realtek RTL8366RB switch. It covers chip detection and reset, vendor jam-table initialization, CPU tagging, port isolation, bridge and STP behavior, VLAN table access, PHY access, cascaded link IRQs, MTU programming, LED setup handoff, MIB counters, and SMI/MDIO driver registration.

## Important APIs/Data Structures
The driver uses many register macros for switch global control, PHY access, VLAN tables, MIB counters, IRQs, port isolation, MAC force mode, and LEDs. `struct rtl8366rb` from the header stores per-port max MTU, PVID state, and optional LED objects. `rtl8366rb_mib_counters` describes counters consumed by `rtl8366_get_ethtool_stats()`. The main exported variant is `rtl8366rb_variant`, which binds `rtl8366rb_switch_ops`, `rtl8366rb_ops`, phylink callbacks, SMI command bytes, and private storage size.

## Control Flow
Detection reads a legacy chip ID register, rejects RTL8366S, initializes Realtek common fields for RTL8366RB, and performs a hardware reset. DSA setup validates the chip ID/version again, selects a revision- or board-specific jam table, writes port isolation defaults, enables green ethernet settings, programs a random switch MAC, enables the CPU tag on the CPU port, sets default MTU state, disables learning, configures VLAN ingress defaults, sets LED behavior, resets VLAN state through the shared RTL8366 helpers, tries cascaded IRQ setup, and registers the user MDIO bus. Phylink forces the CPU port link settings through PAACR registers, while user ports rely on PHY-side autonegotiation. VLAN operations are split between this file's register encoding callbacks and `rtl8366-core.c` helpers.

## Dependencies
This file depends on `realtek.h`, `realtek-smi.h`, `realtek-mdio.h`, `rtl83xx.h`, `rtl8366rb.h`, shared RTL8366 helper exports, DSA, phylink, regmap, irqdomain, OF IRQ parsing, bridge flags, and ethtool. It uses `rtl83xx_lock()` and `map_nolock` for PHY access sequences.

## Integration Points
The DSA integration surface is `rtl8366rb_switch_ops`, including tag protocol `DSA_TAG_PROTO_RTL4_A`, VLAN add/delete via shared helpers, bridge join/leave, bridge flags, STP, fast aging, port enable/disable, MTU callbacks, and HSR helper callbacks. `rtl8366rb_ops` provides the chip backend expected by `rtl8366-core.c`. Optional LEDs are initialized through `rtl8366rb_setup_leds()`, and integrated PHYs are exposed through `rtl83xx_setup_user_mdio()`.

## Risks
The driver relies heavily on undocumented vendor jam tables and board-specific overrides. VLAN support has both a 16-entry member table and a 4K table, and the helper comments show uncertainty about exact enablement requirements. CPU tag and MTU handling require global frame length programming, so one port's MTU affects all ports. IRQ setup creates nested mappings but is optional, so link event behavior must also work without interrupts. The random switch MAC is not stable across boots.

## Test/Build Signals
Build signals include successful linking against the Realtek common module, RTL8366 core helpers, and optional LED support. Runtime validation should cover chip ID/version logs, DSA registration, CPU-port traffic with RTL4_A tags, user MDIO PHY access, bridge join/leave isolation changes, VLAN add/PVID/delete behavior, STP state transitions, ethtool MIB reads, MTU changes across ports, and optional nested link IRQ delivery.
