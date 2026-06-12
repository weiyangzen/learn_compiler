# Research: sources/linux/arch/mips/include/asm/reg.h

## Purpose
This header is a forwarding shim that exposes the MIPS register definitions from the UAPI layer to in-kernel users.

## Important APIs/Data Structures
It defines no local APIs. Its only content is `#include <uapi/asm/reg.h>`.

## Control Flow
There is no runtime control flow. The preprocessing flow simply redirects consumers to the shared user/kernel register constants defined in the UAPI header.

## Dependencies
The only dependency is `uapi/asm/reg.h`.

## Integration Points
Kernel code that includes `asm/reg.h` gets the same register-number constants or layout definitions that are part of the exported ABI, without duplicating them in a private kernel header.

## Risks
The primary risk is indirect: because this header is only a shim, any ABI change in the UAPI header is immediately reflected in kernel users. That is desirable for consistency but means consumers implicitly depend on the UAPI contract.

## Test/Build Signals
The relevant signal is build success of code including `asm/reg.h`. There is no local runtime behavior to validate.
