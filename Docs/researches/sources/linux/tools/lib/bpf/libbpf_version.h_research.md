# Research: sources/linux/tools/lib/bpf/libbpf_version.h

## Purpose
`libbpf_version.h` defines the compile-time libbpf major and minor version used by public headers and version-gated macros.

## Important APIs/Data Structures
- `LIBBPF_MAJOR_VERSION` is defined as `1`.
- `LIBBPF_MINOR_VERSION` is defined as `8`.
- The include guard is `__LIBBPF_VERSION_H`.

## Control Flow
There is no runtime control flow. Including this header exposes version macros to preprocessor logic and C code.

## Dependencies
The file has no includes and depends only on the C preprocessor. It is included by `libbpf_common.h`.

## Integration Points
`libbpf_common.h` uses these macros for `LIBBPF_DEPRECATED_SINCE` gating. Public version functions declared in `libbpf.h` should be consistent with these values at build time. Downstream applications may also use these macros for conditional compilation.

## Risks
The macros must be updated consistently with libbpf releases and exported runtime version strings. If the compile-time macros diverge from implementation metadata, deprecation annotations and application conditional compilation can become wrong. Because this is a small public header, accidental include guard or macro renaming would be a broad compatibility break.

## Test/Build Signals
Build signals are simple header inclusion tests and checks that public version APIs report values consistent with these macros. Deprecation-gating tests indirectly validate that `libbpf_common.h` sees the expected major/minor version.
