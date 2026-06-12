# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/aq_common.h

## Purpose
Provides common Atlantic driver includes plus shared PCI vendor/device identifiers, NIC marketing name, hardware revision constants, and link-rate bit masks.

## Important APIs/Data Structures
The file exports no functions. Important constants include `PCI_VENDOR_ID_AQUANTIA`, AQ/AQC device IDs for older AQtion and newer AQC113/AQC114/AQC115/AQC116 variants, `HW_ATL_NIC_NAME`, hardware revision selectors, normal speed masks (`AQ_NIC_RATE_10G` through half-duplex masks), EEE masks, and aggregate `AQ_NIC_RATE_EEE_MSK`.

## Control Flow
No executable control flow exists. These macros drive device-table matching, capability masks, link-speed advertisement, EEE reporting, and configuration decisions in other Atlantic files.

## Dependencies
Includes Linux Ethernet, PCI, VLAN headers, plus `aq_cfg.h` and `aq_utils.h`, making it a broad common include for driver modules.

## Integration Points
PCI probe logic, firmware negotiation, ethtool link settings, and EEE operations consume these IDs and bit masks. The name string is used by user-facing device or driver reporting.

## Risks
Wrong PCI IDs prevent devices from binding or misidentify hardware variants. Link-rate masks are shared across firmware and ethtool translation paths, so incorrect bits can advertise unsupported speeds or hide valid modes.

## Test/Build Signals
Build validates include dependencies. Runtime signals include PCI device binding for all listed IDs, correct `ethtool` supported/advertised speeds, and proper EEE capability reporting.
