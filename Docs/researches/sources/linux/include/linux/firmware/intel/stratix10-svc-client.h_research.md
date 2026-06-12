# Research: sources/linux/include/linux/firmware/intel/stratix10-svc-client.h

## Purpose
This header defines the client-facing Intel Stratix10 service-layer API above the secure monitor firmware calls.

## Important APIs/Data Structures
It defines client names, service status values, timeout constants, `enum stratix10_svc_command_code`, `struct stratix10_svc_client_msg`, `struct stratix10_svc_command_config_type`, callback data, `struct stratix10_svc_client`, and opaque `struct stratix10_svc_chan`. APIs include channel free, service memory allocate/free, `stratix10_svc_send`, `stratix10_svc_done`, async client add/remove, async send/poll/done, and callback registration through the client structure.

## Control Flow
Clients acquire a service channel, allocate service-accessible buffers when needed, send command messages, receive callback status/data, mark operations done, and release the channel. Async clients submit commands with handlers and poll or complete them later.

## Dependencies
The header is self-contained for declarations and relies on common kernel types supplied by includers.

## Integration Points
FPGA reconfiguration, RSU, FCS, and hwmon drivers integrate with secure firmware through this channel/message abstraction.

## Risks
Timeouts and buffer ownership are important. Failing to call `stratix10_svc_done()` or leaking allocated service memory can block subsequent service users.

## Test/Build Signals
Build signals are Stratix10 service clients. Runtime signals include command submission/completion callbacks, timeout handling, async poll/done behavior, and shared channel cleanup.
