# Research: sources/linux/drivers/net/dsa/qca/qca8k-8xxx.c

## Purpose
This file is the chip/probe and hardware-access implementation for QCA8K-family Ethernet switches. It provides MDIO register transport, optional Ethernet management transport, internal PHY access, switch setup, phylink/PCS handling, management packet callbacks, PM hooks, and MDIO-driver registration.

## Important APIs/Data Structures
- `qca8k_regmap_config` binds QCA8K register access to regmap.
- MDIO helpers such as `qca8k_split_addr()`, `qca8k_set_page()`, and 16/32-bit MII read/write helpers implement indirect register access.
- `qca8k_mgmt_eth_data` and `qca8k_mib_eth_data` coordinate management-frame register and MIB operations through completions and mutexes.
- `qca8k_switch_ops` is the DSA callback table, delegating many operations to `qca8k-common.c`.
- `qca8k_phylink_mac_ops` and `qca8k_pcs_ops` provide MAC and PCS support for CPU/SGMII/RGMII ports.
- `qca8k_match_data` instances describe QCA8327, QCA8328, and QCA833x IDs and MIB counts.

## Control Flow
`qca8k_sw_probe()` allocates private state, handles optional reset GPIO, initializes regmap, validates the switch ID, initializes management completions, fills the DSA switch, and registers it. DSA setup parses port configuration, registers the internal MDIO bus, configures power/LED/PCS state, enables CPU header mode, initializes MIB counters, sets port membership defaults, applies hardware-specific fixups, flushes the FDB, and exposes ageing/LAG limits. Management-frame callbacks receive QCA-tagged ACK/autocast packets and complete waiting register or MIB operations. Remove disables ports and unregisters DSA; PM suspend/resume disables or restores previously enabled ports.

## Dependencies
- QCA DSA tagger support from `<linux/dsa/tag_qca.h>`.
- Kernel MDIO, regmap, phylink, GPIO, OF, DSA, skb, and netdevice APIs.
- Shared declarations and register definitions from `qca8k.h`.
- Optional LED setup through `qca8k_leds.h`.

## Integration Points
- Device tree compatibles `qca,qca8327`, `qca,qca8328`, `qca,qca8334`, and `qca,qca8337` select match data.
- The DSA tagger connects callbacks through `connect_tag_protocol()` for register ACK and MIB autocast handling.
- Internal PHY access is exposed through an internal MDIO bus and can use Ethernet management packets when CPU port 0 is operational.
- Phylink uses the MAC/PCS callbacks to configure RGMII, SGMII, and internal links.

## Risks
- The page-cached MDIO register access path is sensitive to bus locking and page invalidation.
- Ethernet management operations race with conduit availability and require strict sequence/ACK matching.
- CPU port selection and header mode setup are central to packet delivery; wrong CPU-port assumptions can isolate the switch.
- Hardware-specific HOL and flow-control fixups are chip-ID dependent and can affect stability under load.

## Test/Build Signals
- Build signal: linked into `qca8k.o` when `CONFIG_NET_DSA_QCA8K` is enabled.
- Probe signal: switch ID read must match the OF match data.
- Runtime signal: DSA registration should expose seven ports, and QCA-tagged management ACKs should satisfy completions when the conduit is up.
- Functional signal: bridge/VLAN/FDB callbacks from `qca8k-common.c`, phylink link establishment, ethtool MIB reads, suspend/resume, and internal PHY access exercise this file.
