# Research: sources/linux/drivers/firmware/arm_scmi/clock.c

## Purpose

This file implements the SCMI Clock protocol. It discovers clocks, rates, parents, permissions, and notification capabilities, then exposes clock operations for rate, state, parent, and OEM configuration control to SCMI clients.

## Important APIs/Data Structures

- `enum scmi_clock_protocol_cmd` defines Clock commands including attributes, rate get/set, config get/set, parent get/set, permissions, and notifications.
- `struct clock_info` stores protocol-wide state: number of clocks, async request limit, notification command support, per-clock info, and version-specific config callbacks.
- `struct scmi_clock_info` entries are populated with names, rates, ranges, parents, enable latency, permissions, and notification support.
- Iterator callbacks handle paged `CLOCK_POSSIBLE_PARENTS_GET` and `CLOCK_DESCRIBE_RATES` responses.
- `clk_proto_ops` exposes count, info, rate, enable/disable, state, OEM config, and parent operations.
- `clk_protocol_events` exposes rate-changed and rate-change-requested notifications.

## Control Flow

- `scmi_clock_protocol_init()` allocates `clock_info`, fetches protocol attributes, allocates per-clock storage, and loops over each clock to fetch attributes and rates.
- Attribute discovery reads clock names and latency, optionally fetches extended names, notification support, parent lists, permissions, and extended configuration support based on protocol version and feature bits.
- Rate discovery iterates over `CLOCK_DESCRIBE_RATES`, handling either discrete rates or min/max/step triplets, with a quirk hook for known out-of-spec triplet replies.
- `scmi_clock_rate_set()` validates the clock and permissions, optionally uses async set when below the firmware limit, waits for async completion when requested, and tracks current async requests.
- State and OEM config operations dispatch to v1/v2 config callbacks chosen during initialization based on protocol major version.
- Notification operations check per-clock support, enable or disable firmware notification commands, and convert payloads into SCMI notification reports.

## Dependencies

- Depends on SCMI protocol handle transfer and iterator operations from `protocols.h`.
- Depends on `notify.h` for event registration and report conversion.
- Depends on `quirks.h` for the clock-rates triplet workaround.
- Uses kernel sort, endian, unaligned access, atomics, and device-managed allocation APIs.

## Integration Points

- Registers as the SCMI Clock protocol implementation through `DEFINE_SCMI_PROTOCOL_REGISTER_UNREGISTER(clock, scmi_clock)`.
- Provides `struct scmi_clk_proto_ops` consumed by SCMI clock framework/client drivers.
- Integrates with SCMI notification framework for clock rate changed and rate change requested events.
- Consumes Base/core protocol versioning and message support checks to decide which Clock features are available.

## Risks

- Firmware replies for rates and parent lists are paged and variable length; incorrect iterator state can corrupt clock metadata.
- Permission bits must be honored or clients can attempt operations firmware has denied.
- Async rate setting uses an atomic request counter and firmware-reported max; off-by-one behavior can affect whether async or sync paths are used.
- Version-dependent config structs differ; using v3 extended config against older firmware would send malformed payloads.
- Out-of-spec firmware rate triplets are handled only when the matching quirk is enabled.

## Test/Build Signals

- Build signal: `clock.o` is included in `scmi-protocols-y` and registers the protocol.
- Runtime signal: clock protocol debug logs show the discovered version, and per-clock names/rates become available through SCMI clock clients.
- Functional signals include successful `rate_get`, `rate_set`, enable/disable, parent operations, OEM config on supported clocks, and notification delivery.
- Failure signals include `-EACCES` for forbidden controls, `-EOPNOTSUPP` for unsupported extended config, and `-EPROTO` for malformed rate replies.
