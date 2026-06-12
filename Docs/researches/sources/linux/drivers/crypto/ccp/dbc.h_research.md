# Research: sources/linux/drivers/crypto/ccp/dbc.h

## Purpose
Defines the internal PSP Dynamic Boost Control device state and the mailbox buffer union used by `dbc.c`. It is the small interface layer that lets the PSP core own a DBC subdevice without exposing DBC internals broadly.

## Important APIs/Data Structures
- `struct psp_dbc_device` stores `dev`, `psp`, the mailbox page, ioctl mutex, miscdevice, and transport-abstraction fields (`use_ext`, `header_size`, `payload_size`, `result`, `payload`).
- `union dbc_buffer` overlays `struct psp_request` and `struct psp_ext_request` so the same allocation can back both platform-access and extended-mailbox transport.
- Declares `dbc_dev_init()` and `dbc_dev_destroy()` for PSP lifecycle management.

## Control Flow
- This header does not implement logic, but its fields explain the runtime flow in `dbc.c`: init selects one mailbox format, caches the relevant header and payload pointers, then ioctl handlers use those pointers without caring which transport was chosen.

## Dependencies
- Pulls in the DBC UAPI, device/miscdevice types, platform-access request definitions, and `psp-dev.h`.
- Ties the DBC layer to PSP request header layouts rather than defining a DBC-specific transport buffer.

## Integration Points
- Included by `dbc.c` and indirectly coordinated by `psp-dev.c`.
- The `psp_device` struct keeps a `dbc_data` pointer that is expected to point at this structure.

## Risks
- The pointer fields inside `struct psp_dbc_device` are only valid if init sets them consistently with the chosen mailbox union member; misuse would cause writes into the wrong request header format.
- The abstraction is compact but implicit: callers must know that `payload_size`, `result`, and `payload` alias fields inside the allocated mailbox page.

## Test/Build Signals
- Header-level build signal is mostly structural: if PSP request layouts change, this header will force compile-time type mismatches in DBC code.
- The presence of both `psp_request` and `psp_ext_request` in the union signals that both transports are intended build/runtime configurations.
