# Research: sources/linux/include/linux/kho/abi/luo.h

## Purpose
This header defines the Live Update Orchestrator ABI for preserving user-space sessions, preserved files, and file-lifecycle-bound global objects across Kexec Handover.

## Important APIs/Data Structures
Top-level constants define the LUO FDT size, KHO entry name, compatibility string, and live-update counter property. `struct luo_file_ser` stores a handler compatibility string, opaque data handle, and user token. `struct luo_file_set_ser` points to a serialized file array and count.
Session ABI constants name the session node and header property. `struct luo_session_header_ser` and `struct luo_session_ser` describe preserved sessions and their file sets. FLB constants and `struct luo_flb_header_ser`/`struct luo_flb_ser` describe global objects tied to preserved files.

## Control Flow
The pre-update kernel packages LUO state inside a KHO entry named `LUO`, builds a nested LUO FDT, and points FDT properties at packed serialized arrays in preserved memory. The post-update kernel validates compatibility strings, walks session and FLB arrays by count, then dispatches restoration to handlers named by compatible strings.

## Dependencies
It depends on `uapi/linux/liveupdate.h` for session-name limits and on KHO conventions documented by the handover ABI. Structures use fixed-size fields and `__packed` layout.

## Integration Points
LUO integrates live-update session management with KHO, preserved file handlers, memfd preservation, and shared file-lifecycle-bound handlers. Test-only FLB compatibility strings are gated by `CONFIG_LIVEUPDATE_TEST`.

## Risks
The documented FDT example mentions session v1 while the defined constant is `luo-session-v2`; consumers must follow the constants used by code. All packed structures and compatibility strings are ABI contracts. Count fields must be trusted only after validating preserved memory size.

## Test/Build Signals
Tests should cover FDT generation/parsing, compatibility rejection, empty and multi-session arrays, file token/data round trips, FLB count lifecycle behavior, and structure layout stability.
