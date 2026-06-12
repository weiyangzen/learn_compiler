# Research: sources/linux/include/linux/ipmi_smi.h

## Purpose
This header defines the low-level System Management Interface side of IPMI. It is the contract used by KCS/SMIC/BT/SSIF-like SMI drivers to register with the IPMI message handler and exchange raw SMI messages.

## Important APIs and Data Structures
Key types include opaque `struct ipmi_smi`, `enum ipmi_smi_msg_type`, `struct ipmi_smi_msg`, `struct ipmi_smi_handlers`, and `struct ipmi_device_id`. Watch masks are `IPMI_WATCH_MASK_CHECK_MESSAGES`, `IPMI_WATCH_MASK_CHECK_WATCHDOG`, and `IPMI_WATCH_MASK_CHECK_COMMANDS`. Public APIs include `ipmi_add_smi()`, `ipmi_register_smi()`, `ipmi_unregister_smi()`, `ipmi_smi_msg_received()`, `ipmi_smi_watchdog_pretimeout()`, `ipmi_alloc_smi_msg()`, and `ipmi_free_smi_msg()`.

## Control Flow
An SMI driver registers handlers and private send information. The upper layer calls `start_processing()` before messages may be delivered, then sends one `ipmi_smi_msg` at a time through `sender()`. The lower layer completes messages with `ipmi_smi_msg_received()` or reports watchdog pretimeouts.

## Dependencies
The header depends on IPMI message definitions, platform devices, procfs declarations, and the upper IPMI API. It uses `IPMI_MAX_MSG_LENGTH` for fixed message buffers.

## Integration Points
It integrates hardware-facing SMI drivers with IPMI core message routing, event polling, maintenance mode, panic run-to-completion mode, and device identity parsing through `ipmi_demangle_device_id()`.

## Risks
`sender()` is expected not to drop messages silently; errors must be reported as responses. Handler callbacks have interrupt/lock-context restrictions, especially maintenance and polling hooks.

## Test/Build Signals
Builds should include at least one low-level SMI driver. Tests should cover registration, start/shutdown ordering, normal and IPMB direct message formats, watchdog pretimeout delivery, flush/poll paths, and malformed Get Device ID responses.
