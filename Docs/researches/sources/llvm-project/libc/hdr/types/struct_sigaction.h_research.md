# Research: sources/llvm-project/libc/hdr/types/struct_sigaction.h

## Purpose
This proxy header exposes the `struct_sigaction` libc/POSIX type through llvm-libc's full-build type definition or through the platform header in overlay mode.

## Important APIs/Data Structures
The important data structure is `struct_sigaction` itself. This file intentionally has no functions; guard/macro names are `LLVM_LIBC_HDR_TYPES_STRUCT_SIGACTION_H`.

## Control Flow
Preprocessor control selects `LIBC_FULL_BUILD` to include the generated `include/llvm-libc-types/...` definition. In overlay mode it includes the host or overlay header that already declares the type.

## Dependencies
Full-build includes are `include/llvm-libc-types/struct_sigaction.h`. Overlay/support includes are `signal.h`.

## Integration Points
Generated public headers, macro proxies, and implementation code include this file instead of including host headers directly, which keeps full-build and overlay builds using the same spelling for the type dependency.

## Risks
`struct_sigaction` must remain ABI-compatible with the platform expectation for its standards domain. Overlay headers can vary by host libc, while full-build generated definitions must match the target ABI and any related structs or integer widths.

## Test/Build Signals
Header-library builds and generated public-header builds validate the include contract. ABI-sensitive tests should compile code that names the type in the relevant public header and, for structs, checks expected field layout through the generated type definitions.
