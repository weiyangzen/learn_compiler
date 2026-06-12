# Research: sources/llvm-project/libc/test/src/stdio/CMakeLists.txt

## Purpose
`sources/llvm-project/libc/test/src/stdio/CMakeLists.txt` defines the CMake test registration for the LLVM libc `stdio` test directory. It groups related unit tests, maps source files to `add_libc_test` or `add_fp_unittest` targets, and declares the implementation/support dependencies required by those tests.

## Important APIs/Data Structures
Important CMake APIs are `add_custom_target`, `add_libc_test`, `add_fp_unittest`, `foreach`, `DEPENDS`, `HDRS`, `SRCS`, `COMPILE_OPTIONS`, and `LINK_LIBRARIES`. Custom suite targets found here: `libc_stdio_unittests`. Representative test targets include `fileop_test`, `rewind_test`, `ungetc_test`, `setbuf_test`, `setvbuf_test`, `unlocked_fileop_test`, `fopencookie_test`, `snprintf_test`, `fprintf_test`, `printf_test`, `asprintf_test`, `vsnprintf_test`, `vfprintf_test`, `vprintf_test`, `vasprintf_test`, `fscanf_test`, `vfscanf_test`, `sscanf_test` ....

## Control Flow
CMake evaluates any feature guards, creates a directory-level custom target, and then expands explicit or loop-generated test definitions. Each test block binds one source file to its needed libc implementation targets and support libraries so the build graph can compile isolated unit tests.

## Dependencies
The file declares dependencies such as `LibcFPTestHelpers`, `LibcMemoryHelpers`, `libc`, `libc.hdr.sys_stat_macros`, `libc.hdr.types.size_t`, `libc.hdr.types.wint_t`, `libc.hdr.wchar_macros`, `libc.include.inttypes`, `libc.include.stdio`, `libc.include.stdlib`, `libc.include.unistd`, `libc.src.__support.CPP.scope`, `libc.src.__support.CPP.string_view`, `libc.src.__support.FPUtil.fp_bits`, `libc.src.__support.macros.properties.architectures`, `libc.src.errno.errno`, `libc.src.fcntl.open`, `libc.src.stdio.asprintf`, `libc.src.stdio.clearerr`, `libc.src.stdio.clearerr_unlocked`, `libc.src.stdio.fclose`, `libc.src.stdio.fdopen`, `libc.src.stdio.feof`, `libc.src.stdio.feof_unlocked` .... These are build-system dependencies, not C++ includes, and they ensure generated headers, libc objects, support utilities, and test framework helpers are available.

## Integration Points
This CMake file is the integration layer between the source tests in `sources/llvm-project/libc/test/src/stdio` and the broader LLVM libc test build. Parent CMake directories include it to add the local suite to the full libc test graph.

## Risks
Dependency lists can drift from the includes used by individual tests, causing missing target failures or accidental host-libc linkage. Loop-generated targets also risk silently omitting a suffix or applying the wrong support header to a family of tests.

## Test/Build Signals
A good signal is successful CMake configuration plus generation of the listed test targets. Build failures identify missing dependencies or feature-guard problems; runtime failures then belong to the individual source tests registered here.
