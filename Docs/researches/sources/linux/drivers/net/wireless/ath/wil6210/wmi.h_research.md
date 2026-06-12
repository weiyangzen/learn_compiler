# Research: sources/linux/drivers/net/wireless/ath/wil6210/wmi.h

## Purpose

`wmi.h` defines the WIL6210 firmware ABI for the Wireless Module Interface. It is a generated protocol header containing command ids, event ids, capability bits, MIDs, constants, packed command payloads, and packed event payloads used by the host driver and firmware mailbox transport.

The file has no executable control logic. Its value is the contract: `wmi.c` and other WIL6210 code include it so every mailbox command and event is encoded with the expected numeric id, byte layout, alignment, endian type, and flexible-array shape.

## Important APIs and Data Structures

- Common constants include `WMI_MAC_LEN`, `WMI_MAX_SSID_LEN`, `WMI_MAX_IE_LEN`, `WMI_MAX_CHANNEL_NUM`, `WMI_MAX_PLANS_NUM`, `WMI_INVALID_TEMPERATURE`, QoS constants, RF-sector constants, and scheduled-scan limits.
- `enum wmi_mid` defines normal, debug, and broadcast MID values used for multi-interface routing.
- `enum wmi_fw_capability` defines bit positions advertised by firmware for optional features including FTM, RF sectors, power save, thermal throttling, PNO, multi-VIF, FT roaming, AMSDU, raw mode, extended Tx requests, IPA, all-RF temperature sensing, and split rekey.
- `struct wmi_cmd_hdr` is the common per-message WMI header with MID, command/event id, and firmware timestamp.
- `enum wmi_command_id` and `enum wmi_event_id` are the central numeric registries for all host-to-firmware commands and firmware-to-host events.
- Command structures cover connection, disconnection, scans, scheduled scans, FT auth/reassoc, cipher keys, AP IE updates, PCP/P2P control, power management, ring configuration, ADDBA/DELBA, temperature, LED, RF management, radar, FTM/TOF/AOA, scheduling, link monitor, link stats, CQM RSSI, and EDMA descriptor/status rings.
- Event structures mirror firmware replies and unsolicited notifications: ready, connect/disconnect, scan complete, management frame Rx/Tx, BA status, ADDBA request, ring configuration done, P2P/PCP completion, suspend/resume, link monitor, link statistics, temperature, RF-sector results, and command-not-supported events.

## Control Flow

The header participates in control flow indirectly. Callers choose a `WMI_*_CMDID`, fill the corresponding `struct wmi_*_cmd`, and pass it to the mailbox transport. Firmware replies with a `WMI_*_EVENTID` whose payload is decoded by casting to the matching event structure.

Several layouts encode variable data at the end of a fixed header, such as SSID lists, IE blobs, management frames, link-stat records, internal firmware IOCTL payloads, FTM result arrays, channel-info reports, and CQM RSSI threshold lists. Runtime code must use the event length from the mailbox header to validate those payloads before accessing flexible data.

The command/event registries also control dispatch in `wmi.c`: synchronous reply matching compares received event ids against expected ids, while unsolicited event dispatch uses event ids from `enum wmi_event_id`.

## Dependencies

The header depends on Linux fixed-width and endian annotated types being available through the includer context, especially `u8`, `s8`, `__le16`, `__le32`, `__le64`, `DECLARE_FLEX_ARRAY`, `__packed`, and `__counted_by`. It does not include those type headers itself in this file.

Protocol users depend on exact packing. Almost every structure is `__packed`, and many fields are little-endian even when they represent enum values or sizes. Any consumer must convert multi-byte fields with the kernel endian helpers rather than treating them as CPU-endian.

## Integration Points

- `wmi.c` uses this header for every command builder, reply parser, event handler, capability check, and command/event name switch.
- Firmware loading and readiness code consumes `struct wmi_fw_ver_event`, `struct wmi_ready_event`, and the capability bitmap definitions.
- cfg80211-facing paths use scan, connect, disconnect, EAPOL, management frame, scheduled scan, FT roaming, and link monitor event structures.
- Tx/Rx setup uses legacy VRING structures plus enhanced DMA status/descriptor ring structures.
- Debug and calibration functionality uses RF, sector, radar, temperature, AOA/TOF, and internal firmware IOCTL/event structures.

## Risks

- Because the file is generated and ABI-oriented, manual edits risk breaking firmware compatibility even if the C compiler accepts the code.
- Packed structures with flexible arrays require careful length validation by users. The header documents layout but does not enforce safe access.
- Numeric ids include deprecated and shared ids; using the wrong reply event for a command can cause `wmi_call()` timeouts or misdecoded data.
- Some structures contain comments noting firmware/API quirks, such as management IE length behavior. Consumers need to preserve those compatibility assumptions.
- Capability ids are bit positions, not independent values. Misinterpreting them as masks would enable or disable the wrong features.

## Test and Build Signals

- Build success validates that all WMI consumers agree with the names and layouts in this header.
- Sparse/endian-aware checking can help catch missing conversions for `__le16`, `__le32`, and `__le64` fields.
- Runtime signals come from successful command/reply exchanges in `wmi.c`, especially ready, echo, scan, connect, ring setup, suspend/resume, and EDMA setup flows.
- ABI regressions are most likely to appear as firmware command rejection, `WMI_COMMAND_NOT_SUPPORTED_EVENTID`, invalid status values, malformed event length logs, or `wmi_call()` timeouts.
