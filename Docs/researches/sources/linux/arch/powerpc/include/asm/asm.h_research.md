# Research: sources/linux/arch/powerpc/include/asm/asm.h

## Purpose
Tiny assembly helper header that defines the pointer directive string used by some PowerPC assembly sources.

## Important APIs/Data Structures
Its only exported macro is `_ASM_PTR`, currently set to `" .long "` in this subset.

## Control Flow
No control flow; the macro is substituted into assembly sources during preprocessing.

## Dependencies
Depends only on inclusion by assembly-oriented code. The meaning of `_ASM_PTR` assumes the surrounding source understands the target object format and pointer width conventions it wants.

## Integration Points
Acts as a very small compatibility layer for PowerPC asm sources that want a symbolic pointer-directive token rather than embedding it directly.

## Risks
Because the header is so small, any incorrect value has an outsized effect on all users. The fact that it hardcodes `.long` means consumers must know whether that is appropriate for their object layout.

## Test/Build Signals
Build signal is successful preprocessing/assembly of any source that uses `_ASM_PTR`. There is no direct runtime signal.
