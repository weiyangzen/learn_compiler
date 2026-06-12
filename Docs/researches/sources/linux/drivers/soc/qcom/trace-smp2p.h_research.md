# Research: sources/linux/drivers/soc/qcom/trace-smp2p.h

## Purpose
Defines tracepoints for Qualcomm SMP2P state transitions, feature negotiation, inbound notifications, and outbound bit updates.

## Important APIs/Data Structures
- `TRACE_SYSTEM qcom_smp2p` names the trace subsystem.
- `smp2p_ssr_ack` records SSR detection by device name.
- `smp2p_negotiate` records negotiated output features and prints `SMP2P_FEATURE_SSR_ACK`.
- `smp2p_notify_in` records device, client entry name, status bitmap, and value.
- `smp2p_update_bits` records original and new outbound values for an entry.

## Control Flow
No independent runtime flow exists in this header. SMP2P implementation code invokes generated hooks at negotiation, SSR acknowledgement, inbound notification, and update sites; trace macros capture fields from `struct device` and `struct smp2p_entry`.

## Dependencies
Requires Linux tracepoint support, device naming, and SMP2P internal structures/macros visible to the including C file.

## Integration Points
Provides trace events for the SMP2P driver and kernel tracing tools. The event payload links device names and SMP2P entry names to low-level state bit changes.

## Risks
Tracepoint prototypes reference `struct smp2p_entry`, so inclusion order must provide the structure layout before trace hooks are used. Feature flag printing only names currently encoded flags; future feature bits may appear numerically or be omitted from symbolic output.

## Test/Build Signals
Successful compilation creates `qcom_smp2p:*` trace events. Runtime validation is observing negotiation, SSR, notify, and update records while SMP2P endpoints exchange state.
