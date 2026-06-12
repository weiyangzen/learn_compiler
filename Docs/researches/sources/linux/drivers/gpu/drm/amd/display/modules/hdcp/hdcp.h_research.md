# Research: sources/linux/drivers/gpu/drm/amd/display/modules/hdcp/hdcp.h

## Purpose
Defines internal HDCP module state, messages, transition inputs, state IDs, helper predicates, and cross-file prototypes for HDCP 1.x/2.x execution, transitions, DDC, PSP, and logging.

## Important APIs/data structures
Key structures include HDCP1/HDCP2 transition input records, HDCP1/HDCP2 message buffers, `mod_hdcp_connection`, `mod_hdcp_authentication`, `mod_hdcp_state`, `mod_hdcp_event_context`, and `struct mod_hdcp`. Enums define initial, HDCP1 HDMI/DVI, HDCP1 DP, HDCP2 HDMI/DVI, and HDCP2 DP state ranges. Inline helpers classify link mode, current state, protocol family, authenticated states, display containers, timers, auth completion, and retry counts.

## Control flow
Inline helpers implement much of the state-machine plumbing: setting a state clears per-state counters and stops previous timers, state-range checks route execution/transition dispatch, and topology helpers iterate active display slots.

## Dependencies
Includes public `mod_hdcp.h`, `hdcp_log.h`, DRM DP helper, and DRM HDCP helper headers. It references public HDCP configuration, link, display, output, event, and status types.

## Integration points
Shared by `hdcp.c`, HDCP1/HDCP2 execution and transition files, DDC transport, PSP operations, and logging. It is the internal contract binding the protocol state machines.

## Risks
The main `struct mod_hdcp` contains fixed-size arrays and reserved buffer space; message sizes and display limits must match protocol constraints. State IDs are range-checked, so enum ordering is semantically important. Inline container searches depend on display index uniqueness.

## Test/build signals
Build signals include cross-file prototype consistency. Runtime tests should exercise every state range predicate, display slot helper, state reset behavior, timer output helpers, retry reset, and message buffer sizing for maximum repeater topologies.
