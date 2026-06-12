# Research: sources/linux/include/uapi/linux/atmapi.h

## Purpose
`atmapi.h` defines small ABI helpers shared by ATM UAPI headers, primarily alignment control and a userspace-safe opaque kernel-pointer token.

## Important APIs/Data Structures
`__ATM_API_ALIGN` expands to 8-byte alignment under GNU C and empty otherwise. `atm_kptr_t` is an 8-byte opaque token used to represent kernel pointers in userspace/kernel ATM signaling messages without exposing typed pointers.

## Control Flow
Other ATM headers apply `__ATM_API_ALIGN` to structures and fields that must have stable layout across ABI widths. Signaling/control messages pass `atm_kptr_t` handles back to the kernel.

## Dependencies
This header has no external includes and is intended as a common low-level include for ATM UAPI.

## Integration Points
It is included by `atm.h`, `atmsap.h`, `atmsvc.h`, and ATM backend/control headers.

## Risks
Changing alignment would break structure layouts across userspace and kernel. Treating `atm_kptr_t` as a real userspace pointer would be incorrect and unsafe.

## Test/Build Signals
Signals include structure-size/alignment tests for dependent ATM headers and compile checks with GNU and non-GNU C preprocessors.
