# Research: sources/linux/include/linux/usb/typec_dp.h

## Purpose
Defines USB Type-C DisplayPort alternate-mode constants, VDO bit fields, status values, and configuration helpers. It is a compact protocol header consumed by the DP altmode implementation and Type-C routing code.

## Important APIs/Data Structures
Exports the DP SVID, NVIDIA VirtualLink SVID, mode number, `typec_displayport_data`, pin-assignment bits, DP command codes, and macros for interpreting capability, status, and configure VDOs such as signalling rate, receptacle/cable type, HPD state, IRQ HPD, and selected pin assignment.

## Control Flow
A DP altmode driver reads capability VDOs, derives supported UFP-D or DFP-D pin assignments, sends status updates, and constructs configure VDOs with selected signalling, pin assignment, cable type, and DPAM version fields. The header itself contains no executable state machine; it encodes the values used by that state machine.

## Dependencies
Includes `linux/usb/typec_altmode.h` for modal command context and `linux/bitfield.h` for `FIELD_GET`/bitfield helpers. It assumes USB PD structured VDM command macros are available through the Type-C altmode include chain.

## Integration Points
Integrated by Type-C DisplayPort alternate-mode code, USB-C mux drivers, retimers, and DRM/USB role logic that needs to map DP mode state into lane routing and HPD behavior.

## Risks
Bitfield mistakes can select an unsupported lane assignment or signalling rate. The `DP_CONF_PIN_ASSIGNEMENT` spelling is part of the exported macro names, so cleanup must preserve compatibility. Cable-type and UHBR fields must be interpreted according to the negotiated DP Alt Mode revision.

## Test/Build Signals
Build tests should compile the DP altmode driver and any users of the macros. Runtime signals are successful DP mode entry, HPD status propagation, correct mux pin assignment, and expected behavior with passive, retimer, redriver, and optical cables.
