# Research: sources/llvm-project/libc/src/__support/CMakeLists.txt

## Purpose
Declares support-layer libraries used throughout libc, including allocator primitives, string/number conversion helpers, common macros, and the `CPP` support subdirectory.

## Important APIs/Data Structures
Important CMake APIs are `add_subdirectory`, `add_header_library`, `add_object_library`, `libc_set_definition`, and dependency lists. Targets include `block`, `freelist`, `freestore`, `common`, `math_extras`, `sign`, `str_to_integer`, `str_to_float`, and many others.

## Control Flow
CMake first enters `CPP` and `macros`, then defines support targets with their headers, sources, compile options, and dependencies. Some dependency lists are assembled conditionally, for example wctype mode.

## Dependencies
Depends on LLVM libc CMake helper macros, configuration variables such as `LIBC_CONF_FREELIST_MALLOC_BUFFER_SIZE` and `LIBC_CONF_WCTYPE_MODE`, and many `libc.hdr.*` proxy targets.

## Integration Points
It is the central integration layer for support headers used by libc implementations and the shared forwarding headers in this work item.

## Risks
Incorrect dependency declarations can produce fragile include-order success locally but fail in modular builds. Conditional target assembly must match configuration variables exactly.

## Test/Build Signals
Build signal is CMake target generation for support libraries and successful compilation of object libraries such as `freelist` and `freelist_heap`.
