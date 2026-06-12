# Research: sources/linux/drivers/media/platform/qcom/venus/hfi_cmds.c

## Purpose
This file builds HFI command packets for system and session operations. It translates driver structures into firmware wire-format packets, including version-specific property encodings for HFI 1xx, 3xx, 4xx, and 6xx.

## Important APIs/Data Structures
Public packet builders include `pkt_sys_init()`, `pkt_sys_pc_prep()`, resource/property/debug/ping/SSR system builders, `pkt_session_init()`, session command builders, buffer set/unset, ETB/FTB, sequence-header, flush, get-property, set-property, and `pkt_set_version()`. The static `hfi_ver` selects property packetization.

## Control Flow
Simple builders fill header size/type, session ID from `hash32_ptr(cookie)`, and payload fields. Property builders switch on property ID, validate supported enum values/ranges, copy or pack property structs, adjust packet size, and delegate to older-version builders when packet layout is unchanged.

## Dependencies
The file depends on Linux overflow/errno/hash helpers and all HFI protocol structs/constants from `hfi_cmds.h` and `hfi_helper.h`.

## Integration Points
Low-level HFI transport code uses these builders before writing packets into firmware queues. `hfi_create()` calls `pkt_set_version()` based on platform HFI version. Helpers feed property payloads such as frame size, buffer counts, raw format, work mode, bitrate, profile/level, and HDR metadata.

## Risks
Packet size accounting is critical for variable-length payloads. Unsupported or mis-versioned properties return `-EINVAL` or `-ENOTSUPP`, which can block session setup. Pointer-hash session IDs must match message-side lookup. Some property IDs overlap across versions and require careful dispatch.

## Test/Build Signals
Build signals include protocol struct availability. Runtime validation needs session init, buffer registration, ETB/FTB, all configured controls, HFI version variants, SSR trigger, and firmware rejection/error logs for malformed properties.
