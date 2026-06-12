# Research: sources/libunwind/src/hppa/unwind_i.h

## Purpose
- This private HPPA header centralizes architecture-local symbol aliases and forward declarations used by the HPPA libunwind implementation.
- It bridges public HPPA unwind types with the generic `libunwind_i.h` internals so source files can refer to consistent local names.

## Important APIs/Data Structures
- The macro aliases `hppa_lock`, `hppa_local_resume`, `hppa_local_addr_space_init`, and `hppa_scratch_loc` map HPPA helpers onto libunwind's symbol-namespace conventions.
- The header declares `hppa_local_addr_space_init()`, `hppa_local_resume()`, `hppa_scratch_loc()`, and the architecture-specific `setcontext()` alias used by resume paths.

## Control Flow
- There is no runtime control flow in the header itself; its job is to set up compile-time naming and function signatures for other HPPA source files.
- Including it ensures all HPPA compilation units agree on which local symbol names are exported and which generic types back those declarations.

## Dependencies
- The header depends on `<libunwind-hppa.h>` for public HPPA register and ABI types and on `libunwind_i.h` for generic cursor, location, and hidden-symbol definitions.
- It also relies on the generic architecture-object macros like `UNW_OBJ` and `UNW_ARCH_OBJ` to generate the correct symbol names across build modes.

## Integration Points
- Every HPPA implementation file that needs local helper declarations or namespace-safe symbol aliases includes this header.
- The resume and address-space initialization paths integrate through these declarations, making the header part of the port's internal ABI.

## Risks
- Because this header defines naming indirections, a mismatch between aliases and actual exported symbols would break linking or subtly bind the wrong implementation.
- It exposes only declarations, so missing or stale prototypes can survive until integration or architecture-specific build testing catches them.

## Test/Build Signals
- The main build signal is successful compilation of HPPA sources that include this header and resolve the expected architecture-local symbols.
- There are no independent runtime tests in the file; correctness is inferred from downstream HPPA translation units compiling and linking against it.
