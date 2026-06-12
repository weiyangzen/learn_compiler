# Research: sources/linux/tools/arch/x86/include/uapi/asm/errno.h

## Purpose
`errno.h` forwards x86 UAPI errno definitions to the generic errno header.

## Important APIs/Data Structures
- Includes `<asm-generic/errno.h>`.
- Exposes the generic Linux `E*` error number namespace to x86 tool and UAPI consumers.

## Control Flow
There is no control flow or local conditional logic.

## Dependencies
- Depends entirely on `asm-generic/errno.h`.
- Inherits the generic UAPI errno contract and values.

## Integration Points
- Lets code include the architecture path `<asm/errno.h>` while receiving generic Linux error constants.
- Used by assembly and C sources that expect architecture-local UAPI include names.
- `memcpy_64.S` includes `<asm/errno.h>` through the tool arch include path.

## Risks
- If generic errno is unavailable in the tool include path, architecture builds fail.
- Adding local overrides would risk diverging from generic Linux UAPI error values.
- The file has no include guard, relying on the included generic header to guard itself.

## Test/Build Signals
- Successful preprocessing of files including `<asm/errno.h>` is the main signal.
- Compile checks can verify representative constants such as `EINVAL` and `ENODATA` resolve.
- No runtime test is needed because this is a forwarding header.
