# Research: sources/linux/drivers/scsi/isci/scu_event_codes.h

## Purpose
`scu_event_codes.h` defines SCU event encoding macros and event constants. The ISCI driver uses these values to recognize controller errors, transport events, broadcast changes, link/OSSP events, RNC suspend and operation completions, error-count events, and scheduler timeouts.

## Important APIs and Data Structures
The file is macro-only. Event construction macros are `SCU_EVENT_TYPE()`, `SCU_EVENT_SPECIFIC()`, and `SCU_EVENT_MESSAGE()`. Extraction macros are `scu_get_event_type()`, `scu_get_event_specifier()`, and `scu_get_event_code()`.

Important event groups include SMU command/PCQ/register/PCIe errors, transport `SCU_EVENT_ACK_NAK_TIMEOUT_ERROR`, broadcast-change and port-selector events, OSSP link speed and phy events, fatal memory errors, RNC suspend events (`SCU_EVENT_TL_RNC_SUSPEND_TX`, `SCU_EVENT_TL_RNC_SUSPEND_TX_RX`, driver-posted suspend variants), RNC operation completions (`SCU_EVENT_POST_RCN_RELEASE`, `SCU_EVENT_POST_RNC_COMPLETE`, `SCU_EVENT_POST_RNC_INVALIDATE_COMPLETE`), error-count events, and scheduler events such as SMP response no PE, task timeout, and I_T nexus timeout.

## Control Flow
This header has no executable flow. Consumers mask incoming event words to compare only the type, the specifier, or the combined event code. `remote_node_context.c` uses combined-code comparisons for post/invalidate/resume completion and type comparisons for TX or TX/RX suspend events.

## Dependencies
The macros assume `u32` is available. Event values are tightly coupled to the SCU hardware event format: type bits live at `0x0F000000`, specific-code bits at `0x00FC0000`, and the combined event code is the OR of both masks.

## Integration Points
RNC state handling uses these constants to transition between posting, ready, invalidating, resuming, awaiting suspension, and suspended states. Request handling uses the suspend event constants when translating selected completion codes into RNC suspend requests. Controller event processing can use the non-RNC event groups to route link, broadcast, fatal, and scheduler notifications.

## Risks
Because the extraction macros mask only selected fields, any code comparing unmasked event words directly to constants may fail if hardware includes extra bits. Event names also encode policy assumptions: `SCI_SOFTWARE_SUSPEND_EXPECTED_EVENT` in `remote_node_context.h` expects the TX/RX suspend event. Missed RNC operation events can stall posting, invalidation, or resume indefinitely.

## Test and Build Signals
Build validation should cover all users of event names and extraction macros. Runtime signals include successful remote-node post, invalidate, suspend, and resume transitions; correct handling of link events during discovery; and no unexpected-event warnings from `sci_remote_node_context_event_handler()`. Fault-injection or hardware error testing should verify broadcast, task-timeout, and RNC suspend events are decoded with the expected type/specifier masks.
