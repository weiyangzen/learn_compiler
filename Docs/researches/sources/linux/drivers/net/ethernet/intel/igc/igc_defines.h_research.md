# Research: sources/linux/drivers/net/ethernet/intel/igc/igc_defines.h

## Purpose
`igc_defines.h` is the central symbolic definition file for the Intel IGC Ethernet driver subset. It names register bit fields, masks, constants, advertised speeds, descriptor flags, wake-on-LAN bits, flow-control values, PHY/NVM status bits, timestamping controls, TSN controls, RSS fields, EEE/LTR parameters, and common driver error codes.

## Important APIs/Data Structures
This header exports macros rather than functions or structs. Important groups include descriptor alignment requirements (`REQ_TX_DESCRIPTOR_MULTIPLE`, `REQ_RX_DESCRIPTOR_MULTIPLE`), error/status codes (`IGC_SUCCESS`, `IGC_ERR_NVM`, `IGC_ERR_SWFW_SYNC`, and peers), link capability constants (`SPEED_*`, `ADVERTISE_*`, `IGC_ALL_SPEED_DUPLEX_2500`), control/status register bits (`IGC_CTRL_*`, `IGC_STATUS_*`), receive address register fields (`IGC_RAH_*`), interrupt bits (`IGC_ICR_*`, `IGC_IMS_*`), descriptor flags (`IGC_RXD_*`, `IGC_TXD_*`, `IGC_ADVTXD_*`), and management/PHY/NVM definitions.

The file also contains field-preparation helpers for packet-buffer sizing and transmit arbitration, such as `IGC_RXPBSIZE_EXP(x)`, `IGC_TXPB0SIZE(x)`, and `IGC_TXARB_TXQ_PRIO_0(x)`, which depend on Linux `FIELD_PREP`, `FIELD_GET`, `BIT`, and `GENMASK` conventions.

## Control Flow
There is no executable control flow in this header. Its control influence comes from branch conditions in implementation files: e.g. `igc_mac.c` checks `IGC_STATUS_LU`, `IGC_STATUS_SPEED_2500`, pause-advertisement bits, and semaphore bits; `igc_i225.c` polls `IGC_EECD_FLUDONE_I225` and uses EEE/LTR constants; `igc_diag.c` uses masks for register tests; and `igc_ethtool.c` maps user ethtool settings onto these register fields.

## Dependencies
The only direct include is `<linux/bitfield.h>`, with expected availability of Linux bit helpers. The definitions assume register address macros from `igc_regs.h` and accessor macros such as `rd32`, `wr32`, and `array_wr32` are provided elsewhere.

## Integration Points
This header is pulled through `igc_hw.h` and `igc_mac.h`, making it part of most igc implementation files. It is the shared contract between low-level hardware programming, ethtool configuration, PHY/NVM access, timestamping, TSN, and diagnostics. Changing a bit value or mask affects register programming across multiple files.

## Risks
The main risk is semantic drift between hardware documentation and macros. Incorrect masks can silently program reserved bits, misreport speed/duplex, break WoL or EEE, corrupt NVM access flows, or route traffic to wrong queues. The register constants also encode assumptions specific to i225/i226-like hardware, so future device support must check whether reused values remain valid.

## Test/Build Signals
Build signals are compiler coverage from any igc object that includes this header, especially warnings around missing macros or type conversions in bitfield helpers. Runtime signals include ethtool self-tests, link negotiation, WoL configuration, RSS/NFC programming, EEE state changes, PTP timestamping, and TSN/MM offload behavior. Because this file has no standalone tests, regressions usually appear as failures in dependent driver paths.
