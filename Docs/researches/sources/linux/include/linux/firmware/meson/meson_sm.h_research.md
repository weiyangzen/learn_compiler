# Research: sources/linux/include/linux/firmware/meson/meson_sm.h

## Purpose
This header declares Amlogic Meson secure monitor firmware call helpers.

## Important APIs/Data Structures
`struct meson_sm_firmware` is an opaque firmware handle. APIs include `meson_sm_call`, `meson_sm_call_write`, and `meson_sm_call_read` for command execution and buffer transfer.

## Control Flow
Consumers call into secure firmware with a command index and up to five scalar arguments, or use write/read helpers to transfer buffers associated with a secure-monitor command.

## Dependencies
The header is declaration-only and relies on standard kernel integer and size types available to includers.

## Integration Points
Meson platform drivers use this interface for secure firmware services such as SoC information, storage keys, or protected configuration paths implemented outside this header.

## Risks
Secure monitor calls are platform ABI. Incorrect command IDs, argument ordering, or buffer sizes can fail firmware calls or expose stale data.

## Test/Build Signals
Build signals are Meson secure-monitor clients. Runtime signals include successful scalar calls, read/write buffer calls, and error handling on unsupported commands.
