# Research: sources/linux/drivers/media/platform/qcom/venus/hfi.h

## Purpose
This header defines the public Venus HFI abstraction used by the rest of the driver. It describes session/core states, buffer/frame descriptors, event payloads, callback interfaces, operation tables, and high-level HFI function prototypes.

## Important APIs/Data Structures
Key structures are `struct hfi_buffer_desc`, `struct hfi_frame_data`, `union hfi_get_property`, `struct hfi_event_data`, `struct hfi_core_ops`, `struct hfi_inst_ops`, and `struct hfi_ops`. It defines session types, resource IDs, event IDs, core states, and instance states.

## Control Flow
The header implements no runtime control flow. It defines the callback and command surfaces that `hfi.c`, low-level HFI transport code, and instance frontends use.

## Dependencies
It includes Linux IRQ definitions and `hfi_helper.h` for protocol constants and property payload structures. It forward-declares `struct venus_core` and `struct venus_inst`.

## Integration Points
`core.c` supplies `hfi_core_ops`, decoder/encoder instances supply `hfi_inst_ops`, low-level transport supplies `hfi_ops`, and helpers/frontends call the exported `hfi_session_*` functions.

## Risks
This interface mixes synchronous command APIs with asynchronous callbacks. Adding fields to descriptors must stay compatible with packet builders and message handlers. Buffer type and state constants are used across queue, HFI, and firmware-message code.

## Test/Build Signals
Build signals include prototype and structure consistency across HFI implementation files. Runtime signals are correct event delivery, buffer completion callbacks, property get/set behavior, and session state transitions.
