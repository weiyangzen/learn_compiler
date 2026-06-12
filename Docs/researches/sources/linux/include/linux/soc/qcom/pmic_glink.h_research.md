# Research: sources/linux/include/linux/soc/qcom/pmic_glink.h

## Purpose
Defines the Qualcomm PMIC GLINK client API for owner/opcode based request/response and notification messages.

## Important APIs/Data Structures
Owner IDs cover battery manager, USB-C, and USB-C PAN. Message types include request/response and notify. `struct pmic_glink_hdr` is a little-endian owner/type/opcode header. APIs send messages, allocate a device-managed client with message and PDR callbacks, and register the client.

## Control Flow
A subsystem allocates a client for an owner ID, registers it, sends header-prefixed messages, and receives callbacks for responses, notifications, or PDR state changes.

## Dependencies
Depends on device-managed allocation, endian types, and the PMIC GLINK transport implementation.

## Integration Points
Battery, USB-C, and related PMIC clients use this transport to communicate with firmware or PMIC services.

## Risks
Owner IDs and opcodes are protocol ABI. Buffer length must match payload expectations. Callback private data must remain valid for client lifetime.

## Test/Build Signals
Build signals are PMIC GLINK clients compiling. Runtime signals include client registration, request responses, notify callbacks, and PDR callbacks during service restart.
