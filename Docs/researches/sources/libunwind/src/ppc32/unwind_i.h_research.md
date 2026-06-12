# Research: sources/libunwind/src/ppc32/unwind_i.h

## Purpose
Backend glue header that binds PPC32 public definitions to libunwind internals. It centralizes symbol aliases and declarations for local init and resume hooks.

## Important APIs/Data Structures
Important items are the aliases `ppc32_lock`, `ppc32_local_resume`, and `ppc32_local_addr_space_init`, plus declarations for `ppc32_local_addr_space_init()` and `ppc32_local_resume()`.

## Control Flow
No runtime logic; it is an interface-shaping header that standardizes symbol naming under `UNW_OBJ(...)`.

## Dependencies
Depends on `<stdint.h>`, `<ucontext.h>`, `libunwind-ppc32.h`, and `libunwind_i.h`.

## Integration Points
Included throughout the PPC32 backend, especially by init/resume implementations that need shared names and prototypes.

## Risks
Primary risk is interface skew between declarations here and implementations elsewhere, leading to compile/link failures or wrong symbol binding.

## Test/Build Signals
Strong build signal because nearly every PPC32 source includes it; mismatches surface quickly during compilation/linking.
