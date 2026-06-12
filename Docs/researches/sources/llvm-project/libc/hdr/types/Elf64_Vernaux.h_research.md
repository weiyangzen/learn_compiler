# Research: sources/llvm-project/libc/hdr/types/Elf64_Vernaux.h

## Purpose
This proxy header exposes the `Elf64_Vernaux` ELF object-format type through llvm-libc's full-build type definition or through the platform header in overlay mode.

## Important APIs/Data Structures
The important data structure is `Elf64_Vernaux` itself. This file intentionally has no functions; guard/macro names are `LLVM_LIBC_HDR_TYPES_ELF64_VERNAUX_H`.

## Control Flow
Preprocessor control selects `LIBC_FULL_BUILD` to include the generated `include/llvm-libc-types/...` definition. In overlay mode it includes the host or overlay header that already declares the type.

## Dependencies
Full-build includes are `include/llvm-libc-types/Elf64_Vernaux.h`. Overlay/support includes are `elf.h`.

## Integration Points
Generated public headers, macro proxies, and implementation code include this file instead of including host headers directly, which keeps full-build and overlay builds using the same spelling for the type dependency.

## Risks
`Elf64_Vernaux` must remain ABI-compatible with the platform expectation for its standards domain. Overlay headers can vary by host libc, while full-build generated definitions must match the target ABI and any related structs or integer widths.

## Test/Build Signals
Header-library builds and generated public-header builds validate the include contract. ABI-sensitive tests should compile code that names the type in the relevant public header and, for structs, checks expected field layout through the generated type definitions.
