# Research: sources/linux/drivers/net/ethernet/freescale/enetc/enetc4_hw.h

## Purpose
This header defines ENETC4-specific PCI IDs, register offsets, and bitfields for station interface, port, MAC, pseudo-MAC, filtering, capability, timestamp, LSO, and counter registers. It complements older ENETC register definitions in `enetc_hw.h`.

## Important APIs/data structures
Key identity macros are `NXP_ENETC_VENDOR_ID`, `NXP_ENETC_PF_DEV_ID`, and `NXP_ENETC_PPM_DEV_ID`. Station-interface macros cover LSO segmentation flags (`ENETC4_SILSOSFMR0/1`, TCP flag masks), capability registers (`ENETC4_ECAPR0/1/2`), SI enable (`ENETC4_PMR`), promiscuous MAC/VLAN modes, MAC and VLAN filtering capability/drop counters, RSS key registers, primary MAC registers, anti-spoofing bits, MSI-X capability, and hash filter registers.

Port/MAC macros cover link/MAC capabilities, port configuration, operational/status registers, RX discard counters, traffic-class max SDU, MAC command configuration, max frame size, MDIO bases, interrupt events, pause registers, single-step timestamping, extensive RX/TX MAC counters, interface mode, and pseudo-MAC counters.

## Control flow
This file is declarative. Runtime code uses these macros with register read/write helpers to program ENETC4 hardware. For example, `enetc.c` programs `ENETC4_SILSOSFMR0/1` for LSO flag masking and uses `ENETC4_PM_SINGLE_STEP()` for one-step PTP timestamping. `enetc4_debugfs.c` reads `ENETC4_PSIPMMR` and per-SI hash filter registers.

## Dependencies
The macros depend on kernel bit helpers such as `BIT()`, `GENMASK()`, and `FIELD_PREP()` being available through including headers. It assumes MMIO accessors know whether they are reading SI, port, MAC, or pseudo-MAC address spaces.

## Integration points
`enetc.h` includes this header so common ENETC code and ENETC4-specific code can use the register definitions. `enetc.c` uses LSO and timestamp macros, and `enetc4_debugfs.c` uses filtering and promiscuous-mode macros.

## Risks
Register offsets are hardware ABI. Incorrect offsets or field masks can corrupt device configuration or produce misleading statistics. Some macros are parameterized by MAC or SI index, so callers must bound indices according to capability registers. Pseudo-MAC counters overlap conceptually with regular MAC counters but use separate offsets and should not be mixed blindly.

## Test/build signals
Compile coverage should include ENETC4 PF and pseudo-MAC builds. Runtime validation includes capability decoding, LSO operation, MAC filtering/debugfs reads, PTP one-step timestamp configuration, interface mode programming, pause configuration, and ethtool statistics reading from the ENETC4 counter registers.
