# Research: sources/llvm-project/libcxx/include/__cxx03/__configuration/platform.h

## Purpose
`platform.h` detects object format, libc details, and endianness for libc++ configuration.

## Important APIs/Data Structures
It defines one of `_LIBCPP_OBJECT_FORMAT_ELF`, `_LIBCPP_OBJECT_FORMAT_MACHO`, `_LIBCPP_OBJECT_FORMAT_COFF`, `_LIBCPP_OBJECT_FORMAT_WASM`, or `_LIBCPP_OBJECT_FORMAT_XCOFF`, optionally `_LIBCPP_GLIBC_PREREQ`, and either `_LIBCPP_LITTLE_ENDIAN` or `_LIBCPP_BIG_ENDIAN`.

## Control Flow
Preprocessor target macros select the object format. Linux builds include `<features.h>` to discover glibc version support. The header requires `__BYTE_ORDER__` and maps it to libc++ endian macros.

## Dependencies
It depends on `config_site_shim.h`, target predefined macros, and Linux `<features.h>` when compiling on Linux.

## Integration Points
ABI configuration, visibility/export logic, platform workarounds, and endian-sensitive code consume these macros throughout libc++.

## Risks
Unknown object formats fall through without a macro, which may require new platform support. Missing `__BYTE_ORDER__` is a hard error. Cross-compilation relies on compiler target macros being accurate.

## Test/Build Signals
Build signals include successful preprocessing on each supported target family. Configuration tests should verify object-format and endian macros for representative triples.
