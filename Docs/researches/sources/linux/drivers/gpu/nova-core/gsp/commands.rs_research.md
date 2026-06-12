# Research: sources/linux/drivers/gpu/nova-core/gsp/commands.rs

## Purpose
This file defines concrete GSP command and reply wrappers used during early GSP initialization and static information retrieval.

## Important APIs and Data Structures
`SetSystemInfo` builds a `GspSetSystemInfo` command from the PCI device. `SetRegistry` emits a hardcoded packed registry table with three entries. `GspInitDone` models the init-done event. `GetGspStaticInfo` and `GetGspStaticInfoReply` request and parse static GPU information. `GpuNameError` describes invalid name strings.

## Control Flow
`SetSystemInfo::init()` delegates to generated protocol initialization. `SetRegistry` computes variable payload size, writes packed entries with offsets into string data, then appends NUL-terminated keys. `wait_gsp_init_done()` repeatedly receives messages until the init-done event arrives, ignoring unrelated recognized messages via `ERANGE`. `get_gsp_info()` sends `GetGspStaticInfo` and returns the parsed reply; `gpu_name()` validates NUL termination and UTF-8.

## Dependencies
The file depends on PCI/device APIs, command queue traits, generated GSP protocol structs in `gsp/fw/commands`, `SBufferIter`, byte transmutation, C string parsing, and BAR0 for command notification through `Cmdq`.

## Integration Points
`gsp/boot.rs` sends `SetSystemInfo` and `SetRegistry` before starting Booter, waits for init done after sequencer execution, and logs the GPU name returned by `get_gsp_info()`.

## Risks
Registry entries are hardcoded and may need module parameters later. Variable payload offset math must match packed protocol layout. `wait_gsp_init_done()` consumes unrelated messages while waiting, so handlers for important early events may be needed as functionality grows. GPU name parsing handles missing NUL/UTF-8 but only logs a warning upstream.

## Test/Build Signals
Signals include successful packing of registry entries, GSP accepting system/registry commands, init-done event receipt within timeout, and valid GPU name string from static info.
