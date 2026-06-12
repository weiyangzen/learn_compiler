# Research: sources/linux/include/xen/interface/io/protocols.h

## Purpose
This header defines string constants naming Xen I/O protocol ABI variants and selects the native ABI string for the build architecture.

## Important APIs/Data Structures
ABI strings are `XEN_IO_PROTO_ABI_X86_32`, `XEN_IO_PROTO_ABI_X86_64`, `XEN_IO_PROTO_ABI_POWERPC64`, and `XEN_IO_PROTO_ABI_ARM`. `XEN_IO_PROTO_ABI_NATIVE` maps to one of those based on `__i386__`, `__x86_64__`, `__powerpc64__`, `__arm__`, or `__aarch64__`.

## Control Flow
There is only preprocessor control flow. If the architecture is known, the native ABI macro is defined. If not, preprocessing fails with `#error arch fixup needed here`.

## Dependencies
It has no includes. It depends on compiler-provided architecture macros.

## Integration Points
Device protocols can publish or consume a XenStore `protocol` value, such as the USB protocol node, to agree on ring request/response structure layout across frontend and backend.

## Risks
Unsupported architectures fail at compile time. A frontend and backend using different ABI strings can interpret ring structures with incompatible packing or field widths. ARM and AArch64 intentionally share the same ABI string here.

## Test/Build Signals
Build signals are successful preprocessing on each supported architecture and intentional failure on unsupported ones. Runtime signals are matching XenStore protocol strings between communicating endpoints.
