# Research: sources/linux/arch/x86/include/uapi/asm/ist.h

## Purpose
Defines the x86 UAPI structure for Intel SpeedStep/IST boot information carried through boot parameters.

## Important APIs/Data Structures
The central data structure is `struct ist_info`.

## Control Flow
No local executable flow. Boot-time producers populate `ist_info`, and x86 setup code consumes it as part of the larger `boot_params` handoff.

## Dependencies
Includes `linux/types.h` and is directly embedded by `bootparam.h`.

## Integration Points
Used as one field of the zeropage boot ABI, linking bootloaders or firmware-provided information to the kernel’s early platform handling.

## Risks
Low compared with the rest of boot ABI, but structure-layout changes would still break boot-time compatibility for any producer or consumer expecting the current packed layout.

## Test/Build Signals
Build signal is successful inclusion through `bootparam.h`. Runtime signal is correct parsing of IST-related boot data when present.
