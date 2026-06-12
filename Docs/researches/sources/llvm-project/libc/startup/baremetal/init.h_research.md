# Research: sources/llvm-project/libc/startup/baremetal/init.h

## Purpose
Declares startup support interfaces from `init.h` used before or during libc process initialization.

## Important APIs/Data Structures
`extern C declarations: extern uintptr_t __preinit_array_start[]; extern uintptr_t __preinit_array_end[]; extern uintptr_t __init_array_start[]; extern uintptr_t __init_array_end[]; void __libc_init_array`

## Control Flow
No executable flow occurs in the header; it establishes contracts consumed by architecture-specific `.cpp` startup units.

## Dependencies
Includes: `hdr/stdint_proxy.h`, `src/__support/macros/config.h`.

## Integration Points
Integration is direct: startup CMake targets compile the matching implementation and include this header from OS or architecture entrypoints.

## Risks
Startup headers are ABI-sensitive. Field layout, extern symbol names, and linkage annotations must match linker scripts and low-level assembly conventions.

## Test/Build Signals
Build signal is successful compilation of dependents; no standalone runtime test is expected for a declaration header.
