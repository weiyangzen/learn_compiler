# Research: sources/llvm-project/libc/startup/linux/do_start.h

## Purpose
Declares startup support interfaces from `do_start.h` used before or during libc process initialization.

## Important APIs/Data Structures
Exposes startup structs, extern symbols, or function declarations needed by architecture-specific startup code.

## Control Flow
No executable flow occurs in the header; it establishes contracts consumed by architecture-specific `.cpp` startup units.

## Dependencies
Includes: `config/app.h`, `src/__support/macros/config.h`.

## Integration Points
Integration is direct: startup CMake targets compile the matching implementation and include this header from OS or architecture entrypoints.

## Risks
Startup headers are ABI-sensitive. Field layout, extern symbol names, and linkage annotations must match linker scripts and low-level assembly conventions.

## Test/Build Signals
Build signal is successful compilation of dependents; no standalone runtime test is expected for a declaration header.
