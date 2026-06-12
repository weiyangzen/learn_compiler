# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mei/trace.h

## Purpose
This header declares SAP command and ME signaling tracepoints for the iwlmei transport. It provides no-op trace macros when device tracing is disabled.

## Important APIs/data structures
The primary tracepoints are `TRACE_EVENT(iwlmei_sap_cmd)` for SAP shared-memory commands and `TRACE_EVENT(iwlmei_me_msg)` for MEI control messages. `iwlmei_sap_cmd` stores the full SAP command bytes, direction, type, length, and sequence. `iwlmei_me_msg` stores ME message type, direction, and sequence number.

## Control flow
When callers trace a SAP command, the event copies `le16_to_cpu(len) + sizeof(*sap_cmd)` bytes into a dynamic trace array and records decoded metadata. ME message tracing decodes `iwl_sap_me_msg_hdr` fields. The trace include footer registers the header with Linux trace generation.

## Dependencies
The header depends on Linux tracepoint infrastructure and `mei/sap.h` for SAP and ME header layouts. Its enabled path is gated by `CONFIG_IWLWIFI_DEVICE_TRACING`.

## Integration points
`main.c` traces outgoing and incoming MEI messages, outgoing SAP commands, and incoming SAP commands. `trace.c` materializes the tracepoint definitions.

## Risks
The SAP command tracepoint trusts the SAP length field to size the copy. It should only be called after message size validation or on locally constructed commands. `TRACE_INCLUDE_PATH .` assumes the build layout can find the trace headers from this directory.

## Test/build signals
Build with tracing disabled should compile through stubs. Build with tracing enabled should expose trace events and produce decoded command/message records during SAP startup, notification handling, and shared-area signaling.
