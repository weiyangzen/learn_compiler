# Research: sources/libunwind/src/ppc64/unwind_i.h

## Purpose
Central internal interface header for the PPC64 backend. It binds public PPC64 register definitions to libunwind internals and standardizes architecture-specific symbol aliases.

## Important APIs/Data Structures
Important items are aliases `ppc64_lock`, `ppc64_local_resume`, and `ppc64_local_addr_space_init`, plus declarations for those functions. It also imports `libunwind-ppc64.h` and `libunwind_i.h`.

## Control Flow
No runtime logic; it exists to keep symbol naming and prototypes consistent across PPC64 translation units.

## Dependencies
Depends on `<stdint.h>`, `<ucontext.h>`, `libunwind-ppc64.h`, and `libunwind_i.h`.

## Integration Points
Included throughout the PPC64 backend, especially by init/resume/register-access code.

## Risks
Primary risk is interface skew between declarations and implementations, leading to compile/link failures or wrong symbol binding.

## Test/Build Signals
Strong build signal because almost every PPC64 file includes it and depends on its declarations.
