# Research: sources/linux/tools/arch/mips/include/asm/errno.h

## Purpose
This non-UAPI wrapper exposes MIPS errno definitions to tools and defines the maximum architecture errno value.

## Important APIs/Data Structures
- Includes `<uapi/asm/errno.h>`.
- Defines `EMAXERRNO` as `1133`, matching the largest errno value in the MIPS UAPI table.

## Control Flow
There is no runtime flow. The header only composes UAPI definitions and a max constant.

## Dependencies
It depends on the local MIPS UAPI errno header.

## Integration Points
Error checking paths that need the architecture maximum errno include this wrapper rather than the raw UAPI header.

## Risks
`EMAXERRNO` must stay synchronized with UAPI definitions, especially `EDQUOT` at 1133. If the UAPI table changes and this value does not, syscall-error classification may be wrong.

## Test/Build Signals
Successful preprocessing of MIPS tools errno consumers and tests that classify negative syscall return values up to `-EMAXERRNO` are the expected signals.
