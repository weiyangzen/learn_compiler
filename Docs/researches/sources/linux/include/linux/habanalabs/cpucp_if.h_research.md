# Research: sources/linux/include/linux/habanalabs/cpucp_if.h

## Purpose
This header defines the HabanaLabs host-to-CpuCP firmware ABI for packets, event-queue entries, hardware-monitor attributes, NIC data, security attestation, HBM events, and device information.

## Important APIs/Data Structures
Event queue structures include `hl_eq_header`, ECC/RAZWI/SEI/interrupt data, `hl_eq_entry`, and event IDs. `struct cpucp_packet` is the generic command/result packet with unions for values, addresses, sensor indexes, I2C, PLL, data sizes, status masks, port indexes, subindexes, and nonces. Additional packet wrappers handle IRQ arrays, NIC status, and array data. Device data structures include `cpucp_info`, sensors, security info, NIC info/status, HBM row replacement info, attestation reports, signed device info, and monitor dumps.

## Control Flow
The host driver builds CpuCP packets, writes them to firmware queues, waits for fence/result fields, and decodes return codes. Firmware emits event-queue entries for asynchronous power, thermal, heartbeat, ECC, RAZWI, HBM SEI, ARC, and address-decode events. Info and attestation commands return packed structures defined here.

## Dependencies
The header depends on Linux fixed-width types, Ethernet address length, and `hl_boot_if.h` for shared version and boot communication definitions.

## Integration Points
HabanaLabs accelerator drivers use this ABI for hwmon sensors, PLL and power data, NIC configuration, firmware health, boot/security state, page discard, and passthrough queries. It also shares enums with firmware, so it is a cross-component contract.

## Risks
The file is ABI-sensitive: enum order comments explicitly forbid reordering for MSI and PLL values. Endianness is fixed through `__le*` fields. Variable/flexible payloads require length validation. Security and attestation buffers have strict maximum sizes.

## Test/Build Signals
Build signals include HabanaLabs driver compilation against firmware ABI. Runtime signals include packet return-code handling, event queue parsing, hwmon/NIC information retrieval, HBM ECC event decoding, and successful secure attestation or signed device-info verification.
