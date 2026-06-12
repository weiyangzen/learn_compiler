# Research: sources/llvm-project/libc/hdr/types/CMakeLists.txt

## Purpose
This CMake file registers proxy header libraries for llvm-libc public type headers.

## Important APIs/Data Structures
Important CMake entry points and targets include `char8_t`, `char32_t`, `mbstate_t`, `div_t`, `struct_dl_phdr_info`, `ldiv_t`, `lldiv_t`, `sigset_t`, `siginfo_t`, `struct_epoll_event`, `struct_flock`, `struct_flock64`.

## Control Flow
The file repeatedly calls `add_proxy_header_library`, naming the generated header target, the proxy header file, overlay dependencies, and full-build dependencies on `llvm-libc-types` definitions or system headers.

## Dependencies
Referenced llvm-libc dependency targets include `libc.hdr.fcntl_overlay`, `libc.hdr.stdint_proxy`, `libc.hdr.stdio_overlay`, `libc.hdr.stdlib_overlay`, `libc.hdr.uchar_overlay`, `libc.hdr.wchar_overlay`, `libc.include.arpa_inet`, `libc.include.dlfcn`, `libc.include.fcntl`, `libc.include.fenv`, `libc.include.llvm-libc-types.ACTION`, `libc.include.llvm-libc-types.ENTRY`.

## Integration Points
This file is part of llvm-libc's build graph; downstream generated headers or fuzzer executables depend on the targets declared here.

## Risks
The target list must stay synchronized with the proxy headers and generated type definitions. Missing overlay dependencies can make overlay mode compile against incomplete host declarations.

## Test/Build Signals
CMake configure success, target generation, and successful builds of the named header/fuzzer targets are the primary signals. For fuzzer files, successful sanitizer/libFuzzer linkage is also significant.
