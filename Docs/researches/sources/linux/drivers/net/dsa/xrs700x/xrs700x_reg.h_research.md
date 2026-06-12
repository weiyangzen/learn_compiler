# Research: sources/linux/drivers/net/dsa/xrs700x/xrs700x_reg.h

## Purpose
This header defines the XRS700x switch register map used by the shared XRS700x driver and its bus frontends. It names register base addresses, per-port address formulas, feature registers, and bit definitions for port state, HSR/PRP, PTP, counters, MAC table, timestamping, and VLAN configuration.

## Important APIs/Data Structures
- Base-address macros include `XRS_DEVICE_ID_BASE`, `XRS_GPIO_BASE`, `XRS_PORT_BASE(x)`, `XRS_RTC_BASE`, `XRS_TS_BASE(x)`, and `XRS_SWITCH_CONF_BASE`.
- Per-port register macros cover general state (`XRS_PORT_STATE`, `XRS_PORT_VLAN`, `XRS_PORT_FWD_MASK`), HSR/PRP (`XRS_HSR_CFG`), PTP delays, counters, and inbound policy Ethernet address filters.
- Counter macros enumerate paired low/high 16-bit statistic registers for RX/TX octets, packet classes, errors, HSR/PRP events, and drop counts.
- Switch-level macros define control/status registers such as `XRS_GENERAL`, interrupt registers, MAC table registers, timestamp FIFOs, and `XRS_VLAN(v)`.

## Control Flow
This file has no executable control flow. Its macro formulas are evaluated by C users when constructing register offsets for regmap reads/writes. Per-port formulas compose a port base with block offsets, while switch-global formulas compose the switch configuration base with general, timestamp, or VLAN sub-blocks.

## Dependencies
The header expects Linux bit macros such as `BIT()` to be available before use. It is consumed by XRS700x implementation files that know how to access these offsets over a specific transport, including MDIO via `xrs700x_mdio.c`.

## Integration Points
The register definitions are the shared hardware contract between the transport regmap and the switch logic. `XRS_VLAN(v)` is also used by the MDIO regmap configuration to define its maximum address. Port, counter, PTP, MAC table, and VLAN macros provide stable symbolic names for DSA operations implemented outside this header.

## Risks
The register map is entirely preprocessor-based, so incorrect constants compile cleanly but access the wrong hardware locations. Many counter registers are expressed relative to `XRS_PORT_CNT_BASE(0)`, which makes correct higher-level port offset handling important. Because the macros encode 16-bit register spacing, users must preserve stride and low/high ordering when forming multiword values.

## Test/Build Signals
Build failures would normally surface as missing bit helpers or undefined macro consumers, not as validation of register correctness. Runtime validation comes indirectly from successful switch probing, sane device IDs, working port setup, readable counters, functional VLAN/FDB behavior, and absence of register-access errors in transport drivers.
