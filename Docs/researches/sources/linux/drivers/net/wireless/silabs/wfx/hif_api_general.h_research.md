# Research: sources/linux/drivers/net/wireless/silabs/wfx/hif_api_general.h

## Purpose
`hif_api_general.h` defines the common WF200 HIF envelope, general request/confirmation/indication IDs, status codes, startup capabilities, generic indications, error/exception payloads, rate indexes, and secure-link state.

## Important APIs/Data Structures
`struct wfx_hif_msg` is the common header for all HIF messages. `struct wfx_hif_ind_startup` carries firmware version, API version, MAC addresses, buffer sizes, and capabilities. `struct wfx_hif_req_configuration` carries PDS data. Generic indication structs carry RX stats or TX power loop info.

## Control Flow
All HIF TX code creates `wfx_hif_msg` envelopes, and BH/RX code validates sequence numbers and dispatches by ID. Startup indication data populates `wfx_dev->hw_caps`; generic/error/exception indications update debug stats or freeze the chip.

## Dependencies
It includes kernel types and Ethernet address definitions and is included by command and MIB API headers.

## Integration Points
This file is the base firmware ABI for probe, PDS configuration, shutdown, diagnostics, and all request/confirmation matching.

## Risks
The HIF header bitfield layout and status-code endian definitions are firmware ABI sensitive. Unsupported secure-link enforced mode is detected from startup capabilities, so misreading this structure affects probe decisions.

## Test/Build Signals
Signals include startup indication parsing, correct firmware/API version logging, PDS configuration command success, generic stats display, and clear logs for firmware errors or exceptions.
