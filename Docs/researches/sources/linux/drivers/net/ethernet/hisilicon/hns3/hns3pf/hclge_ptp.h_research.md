# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_ptp.h

## Purpose

`hclge_ptp.h` defines the HNS3 PF PTP hardware interface and driver-side PTP state. It provides register offsets, bit masks, firmware command payload structures, timestamping mode enums, the main `struct hclge_ptp`, and prototypes used by PF data paths, timestamp configuration paths, and lifecycle code.

## Important APIs and Data Structures

- PTP register offsets cover TX timestamp sequence/nsec/sec registers, current time registers, time sync/adjust registers, cycle quotient/denominator/numerator registers, and cycle adjustment control.
- Flag bits `HCLGE_PTP_FLAG_EN`, `HCLGE_PTP_FLAG_TX_EN`, and `HCLGE_PTP_FLAG_RX_EN` track hardware PTP enablement and TX/RX timestamping state.
- `struct hclge_ptp_cycle` stores quotient, numerator, and denominator for hardware clock cycle calculation.
- `struct hclge_ptp` owns the PF back pointer, PHC pointer, outstanding TX skb, flags, MMIO base, `ptp_clock_info`, current hardware timestamp config, register lock, cached hardware config, last TX sequence id, cycle values, and TX/RX diagnostic counters.
- `struct hclge_ptp_int_cmd` is the PTP interrupt enable command payload.
- `struct hclge_ptp_cfg_cmd` is the PTP mode configuration command payload with enable, TX/RX enable, UDP type, and message filter fields.
- Enums define UDP encapsulation and PTP message filter modes.
- `hclge_ptp_get_hdev()` maps a `ptp_clock_info` callback back to `struct hclge_dev`.
- Prototypes expose TX/RX timestamp helpers, get/set timestamp config, init/uninit, ethtool timestamp info, and config query.

## Control Flow

This header contains only the inline `hclge_ptp_get_hdev()`. Its purpose is to support callback control flow from Linux PHC operations back into the PF device. Other control flow is implemented in `hclge_ptp.c`, where these register offsets and command structures are used to initialize the PHC, program timestamp filters, and read/write hardware time.

## Dependencies

- Linux PTP clock kernel API, net timestamp API, and core types.
- Forward declarations for `struct hclge_dev` and `struct ifreq`.
- Consumers also require HNS3 command and handle definitions through surrounding PF headers.

## Integration Points

- Included by `hclge_main.h`, making `struct hclge_ptp *ptp` available in `struct hclge_dev`.
- Used by the PF TX/RX packet paths to set or retrieve hardware timestamps.
- Used by ethtool/ioctl timestamp configuration operations.
- Register offsets bind the driver to the PTP block at `HCLGE_PTP_REG_OFFSET` inside the hardware BAR.

## Risks

- The register masks and bit shifts encode hardware ABI; incorrect changes can break PHC time, cycle adjustment, or packet timestamp parsing.
- `struct hclge_ptp` includes counters and state touched by data path, interrupt/service path, and config paths. The register lock protects MMIO time registers, but not every field is lock-protected.
- Firmware command payloads are fixed-size descriptor overlays; field sizes and endian annotations must remain compatible with firmware.
- TX timestamp state stores an skb reference and must be cleared on timeout/uninit to avoid leaks.

## Test and Build Signals

- Compile coverage confirms Linux PTP APIs and HNS3 PF structures are available.
- Runtime validation includes PHC registration, timestamp config commands, TX/RX timestamp delivery, PHC get/set/adjust operations, and clean teardown.
