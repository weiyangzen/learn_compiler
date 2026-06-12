# Research: sources/linux/arch/arm/include/asm/auxvec.h

## Purpose
Forwards ARM aux-vector definitions to the UAPI header.

## Important APIs/data structures
- Sole content: `#include <uapi/asm/auxvec.h>`.

## Control flow
No executable logic; inclusion exposes the user/kernel ABI constants defined in the UAPI header.

## Dependencies
Depends on the exported UAPI auxvec definitions.

## Integration points
Used wherever ARM aux-vector constants are needed in-kernel while keeping the architecture ABI centralized in the UAPI layer.

## Risks
This header has no local logic; any ABI risk lives in the included UAPI file.

## Test/build signals
Signal is successful preprocessing and consistency with the UAPI definition set.
