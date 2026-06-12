# Research: sources/linux/tools/arch/x86/include/uapi/asm/mman.h

## Purpose
`mman.h` defines the x86-specific `MAP_32BIT` mmap flag and includes the generic memory-mapping UAPI definitions.

## Important APIs/Data Structures
- `MAP_32BIT` is defined as `0x40`.
- Includes `<uapi/asm-generic/mman.h>` for the rest of the mmap/protection/shared mapping constants.

## Control Flow
There is no runtime control flow. The preprocessor provides the architecture-specific flag before loading generic definitions.

## Dependencies
- Depends on `uapi/asm-generic/mman.h`.
- Uses an include guard named `TOOLS_ARCH_X86_UAPI_ASM_MMAN_FIX_H`.

## Integration Points
- User-space and tools include this when they need x86 mmap flags.
- `MAP_32BIT` is specific to x86-64 low-address allocation behavior and must be visible beside generic mmap flags.
- Generic memory-management UAPI remains centralized in the asm-generic header.

## Risks
- Wrong `MAP_32BIT` value would break programs depending on low 2GB placement.
- Omitting the generic include would remove common `PROT_*` and `MAP_*` definitions.
- Consumers must understand that `MAP_32BIT` is architecture-specific and not portable.

## Test/Build Signals
- Compile tests should verify `MAP_32BIT` and generic mmap constants are both available.
- Runtime mmap tests can verify `MAP_32BIT` behavior only on supported x86-64 environments.
- Header selftests should ensure no duplicate definition conflict with generic headers.
