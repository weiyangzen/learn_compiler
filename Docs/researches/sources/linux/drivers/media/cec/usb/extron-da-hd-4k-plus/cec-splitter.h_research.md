# Research: sources/linux/drivers/media/cec/usb/extron-da-hd-4k-plus/cec-splitter.h

## Purpose
This header defines the private CEC splitter state model and helper prototypes used by the Extron DA HD 4K Plus driver.

## Important APIs/Data Structures
`struct cec_splitter_port` tracks a port’s adapter, active-source state, sink presence, pending power/latency request sequence numbers and timestamps, video latency, and power status. `struct cec_splitter` tracks the device, output port list, destination logical addresses for aggregated replies, and standby state. It declares the splitter input/output receive, configuration, cancellation, and poll helpers.

## Control Flow
There is no executable flow in the header. It defines the state that `cec-splitter.c` updates in response to CEC messages and that `extron-da-hd-4k-plus.c` embeds in its port/device structures.

## Dependencies
It depends on the CEC framework types through including C files and assumes each splitter port has an associated `struct cec_adapter`.

## Integration Points
`extron-da-hd-4k-plus.h` embeds `struct cec_splitter` and `struct cec_splitter_port`, making this header the bridge between generic splitter policy and Extron-specific port state.

## Risks
The structure embeds timing and sequence bookkeeping that must stay consistent with CEC nonblocking transmit behavior. Changing fields requires coordinated changes in both splitter logic and Extron driver glue.

## Test/Build Signals
Compilation verifies prototypes and embedded structs are visible. Runtime validation is through splitter state transitions and timeout behavior in the Extron driver.
