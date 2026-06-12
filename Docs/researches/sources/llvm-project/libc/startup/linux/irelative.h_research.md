# Research: sources/llvm-project/libc/startup/linux/irelative.h

## Purpose
Declares startup support interfaces from `irelative.h` used before or during libc process initialization.

## Important APIs/Data Structures
`extern C declarations: [[gnu::weak, gnu::visibility("hidden")]] extern const ElfW(Rela) __rela_iplt_start[]; // NOLINT [[gnu::weak, gnu::visibility("hidden")]] extern const ElfW(Rela) __rela_iplt_end[]; `

## Control Flow
No executable flow occurs in the header; it establishes contracts consumed by architecture-specific `.cpp` startup units.

## Dependencies
Includes: `hdr/link_macros.h`, `hdr/stdint_proxy.h`, `src/__support/macros/config.h`.

## Integration Points
Integration is direct: startup CMake targets compile the matching implementation and include this header from OS or architecture entrypoints.

## Risks
Startup headers are ABI-sensitive. Field layout, extern symbol names, and linkage annotations must match linker scripts and low-level assembly conventions.

## Test/Build Signals
Build signal is successful compilation of dependents; no standalone runtime test is expected for a declaration header.
