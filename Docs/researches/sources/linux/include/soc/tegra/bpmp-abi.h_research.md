# Research: sources/linux/include/soc/tegra/bpmp-abi.h

## Purpose

This header is the firmware ABI contract for NVIDIA Tegra BPMP message-request (MRQ) IPC. It defines the packed wire format, message size limits, MRQ IDs, command IDs, request/response payload structures, and BPMP error-code namespace shared by the CPU-side Linux driver and BPMP firmware.

## Important APIs/data structures

- `struct mrq_request` and `struct mrq_response`: fixed headers placed at the front of each IVC frame, carrying the MRQ ID, flags/options, optional transaction ID, payload length, CRC, and response error code.
- `BPMP_MAIL_DO_ACK`, `BPMP_MAIL_RING_DB`, and `BPMP_MAIL_CRC_PRESENT`: protocol option bits that decide whether a response is expected, whether a doorbell is rung, and whether CRC/length/xid fields are valid.
- `MSG_MIN_SZ` and `MSG_DATA_MIN_SZ`: fixed message-frame sizing assumptions used by the Linux BPMP mailbox wrapper.
- MRQ IDs such as `MRQ_RESET`, `MRQ_I2C`, `MRQ_CLK`, `MRQ_QUERY_ABI`, `MRQ_THERMAL`, `MRQ_PG`, `MRQ_BWMGR`, `MRQ_ISO_CLIENT`, `MRQ_PWR_LIMIT`, `MRQ_PCIE`, `MRQ_HWPM`, `MRQ_DVFS`, and `MRQ_PPP_PROFILE`.
- Command enums and payload unions for each service family, including clock rate/parent/enabled state, powergate state/name queries, thermal zone temperature/trip handling, reset controls, I2C transfers, debug/debugfs file operations, ring-buffer console access, memory bandwidth and latency management, UPHY/PCIe controls, telemetry, power limits/models, throttle, error correction, C2C, CR7, hardware performance monitor, and DVFS.
- `BPMP_E*` constants: firmware-side errno-like values returned through MRQ response headers.

## Control flow

The CPU constructs an IVC frame containing `struct mrq_request` followed by the MRQ-specific request payload. The MRQ number selects a command family, and many families then use a `cmd` field plus a union to select a subcommand payload. `BPMP_MAIL_DO_ACK` requests a response frame; `BPMP_MAIL_RING_DB` asks the peer to signal completion; `BPMP_MAIL_CRC_PRESENT` enables the newer xid, payload length, and CRC validation fields.

BPMP replies with `struct mrq_response` followed by the MRQ-specific response payload. The response error code reports BPMP protocol or service failures independently from any data returned in the payload. Some MRQ families also allow BPMP-originated requests back to the CPU, for example thermal trip notifications.

## Dependencies

The header is intentionally low-level and mostly self-contained. It conditionally includes standard integer and size definitions for non-Linux ABI consumers, uses `__attribute__((packed))` unless the environment provides an ABI packing macro, and has compatibility macros for empty structs and anonymous unions. Linux-facing code includes it from `bpmp.h`, and firmware/non-Linux users can include the same ABI definitions when they provide equivalent integer types.

## Integration points

`include/soc/tegra/bpmp.h` wraps this ABI in Linux transport structures and transfer APIs. BPMP-backed Tegra clock, reset, powergate, thermal, debugfs, memory-controller bandwidth, I2C, UPHY/PCIe, telemetry, and power-management drivers build their messages using these constants and packed payloads. Firmware compatibility is negotiated with `MRQ_QUERY_ABI` and ABI ratchet messages, so new clients should query support before relying on optional or platform-specific MRQs.

## Risks

This file is a wire ABI: field sizes, packing, enum values, message lengths, and array bounds are externally visible and cannot be changed casually. CRC-present operation makes payload length and xid handling security- and safety-relevant on newer platforms. The large union-based payload set is easy to misuse if callers send the wrong subcommand size or assume an MRQ exists on every SoC generation. Error constants look like Linux errno numbers but are BPMP ABI values and must be translated or handled carefully.

## Test/build signals

Build signals include successful compilation of BPMP, clock, reset, powergate, thermal, memory-controller, and platform drivers that include this header. Runtime signals include successful `MRQ_PING`, positive `MRQ_QUERY_ABI` responses for required services, sane clock/reset/powergate enumeration, and lack of `BPMP_EBADMSG`, `BPMP_EBADCMD`, or `BPMP_ENOHANDLER` responses during probe. Functional-safety configurations should additionally exercise CRC-present messages and invalid-length rejection paths.
