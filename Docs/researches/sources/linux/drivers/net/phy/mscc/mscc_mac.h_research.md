# Research: sources/linux/drivers/net/phy/mscc/mscc_mac.h

## Purpose

This header defines the MSCC line-MAC register map and bitfield helpers used by VSC85xx PHY support. It covers MAC enable/reset, mode, frame length/tag parsing, advanced checks, link-fault signaling, loopback, packet-info behavior, pause-frame control, sticky status, traffic counters, and a small 1588 top-level mode register.

## Important APIs/Data Structures

- Register offsets span configuration, pause control, status, 32-bit packet/error counters, and 40-bit byte counters.
- `MSCC_MAC_CFG_ENA_CFG_*` bits control RX/TX clocks, software resets, and RX/TX enablement.
- `MSCC_MAC_CFG_MODE_CFG_*`, `MAXLEN`, `TAGS`, `ADV_CHK`, `LFS`, `LB`, and `PKTINF` macros define frame processing and validation behavior.
- Pause macros configure TX pause values/modes, RX pause detection/reaction/drop behavior, and expose pause state bits.
- `MSCC_PROC_IP_1588_TOP_CFG_STAT_MODE_CTL_*` selects the protocol mode for the 1588 top-level block.

## Control Flow

The header itself has no executable control flow. Driver code uses these constants to compose MAC CSR reads and writes, typically enabling clocks, clearing resets, programming frame handling and pause behavior, enabling traffic, and reading status/counter offsets for diagnostics.

## Dependencies

It depends on kernel `BIT()` and `GENMASK()` macros and on consuming MSCC code that provides the CSR read/write transport. It is paired with the broader `mscc.h` CSR target definitions and with related datapath headers such as `mscc_fc_buffer.h`.

## Integration Points

The definitions support MSCC MAC configuration in the VSC85xx PHY driver and optional MACsec/PTP datapath setup. Counter offsets integrate with ethtool statistics or internal diagnostics, while packet-info and 1588 mode fields affect how MAC, MACsec, and timestamping blocks share frames.

## Risks

Many helpers are simple shifts without input clamping, so invalid values can corrupt adjacent fields. Enabling RX/TX before clocks, reset release, pause handling, and packet-info fields are programmed can produce transient drops or malformed frames. Counter width is mixed between 32-bit packet counters and paired 40-bit byte counters, so readers must combine the right registers and handle rollover.

## Test/Build Signals

Build signals are successful compilation of MSCC consumers. Runtime signals include MAC clock/enable sequencing without link disruption, expected pause-frame behavior, valid ethtool or debug counters, working loopback/status sticky handling when exercised, and correct timestamping/MACsec operation when packet-info or 1588 protocol mode fields are configured.
