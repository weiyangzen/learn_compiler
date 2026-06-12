# Research: sources/llvm-project/libc/test/src/stdfix/CMakeLists.txt

## Purpose
`sources/llvm-project/libc/test/src/stdfix/CMakeLists.txt` defines the CMake test registration for the LLVM libc `stdfix` test directory. It groups related unit tests, maps source files to `add_libc_test` or `add_fp_unittest` targets, and declares the implementation/support dependencies required by those tests.

## Important APIs/Data Structures
Important CMake APIs are `add_custom_target`, `add_libc_test`, `add_fp_unittest`, `foreach`, `DEPENDS`, `HDRS`, `SRCS`, `COMPILE_OPTIONS`, and `LINK_LIBRARIES`. Custom suite targets found here: `libc-stdfix-tests`. Representative test targets include `abs`, `sqrt`, `round`, `bits`, `countls`, `idiv`, `uhksqrtus_test`, `uksqrtui_test`, `exphk_test`, `expk_test`, `macros_test`.

## Control Flow
CMake evaluates any feature guards, creates a directory-level custom target, and then expands explicit or loop-generated test definitions. Each test block binds one source file to its needed libc implementation targets and support libraries so the build graph can compile isolated unit tests.

## Dependencies
The file declares dependencies such as `libc-stdfix-tests`, `libc.hdr.signal_macros`, `libc.include.llvm-libc-types.int_hk_t`, `libc.include.llvm-libc-types.int_hr_t`, `libc.include.llvm-libc-types.int_k_t`, `libc.include.llvm-libc-types.int_lk_t`, `libc.include.llvm-libc-types.int_lr_t`, `libc.include.llvm-libc-types.int_r_t`, `libc.include.llvm-libc-types.uint_uhk_t`, `libc.include.llvm-libc-types.uint_uhr_t`, `libc.include.llvm-libc-types.uint_uk_t`, `libc.include.llvm-libc-types.uint_ulk_t`, `libc.include.llvm-libc-types.uint_ulr_t`, `libc.include.llvm-libc-types.uint_ur_t`, `libc.include.stdfix`, `libc.src.__support.CPP.bit`, `libc.src.__support.FPUtil.basic_operations`, `libc.src.__support.FPUtil.sqrt`, `libc.src.__support.fixed_point.fx_bits`, `libc.src.__support.fixed_point.fx_rep`, `libc.src.__support.fixed_point.sqrt`, `libc.src.math.exp`, `libc.src.stdfix.`, `libc.src.stdfix.abs` .... These are build-system dependencies, not C++ includes, and they ensure generated headers, libc objects, support utilities, and test framework helpers are available.

## Integration Points
This CMake file is the integration layer between the source tests in `sources/llvm-project/libc/test/src/stdfix` and the broader LLVM libc test build. Parent CMake directories include it to add the local suite to the full libc test graph.

## Risks
Dependency lists can drift from the includes used by individual tests, causing missing target failures or accidental host-libc linkage. Loop-generated targets also risk silently omitting a suffix or applying the wrong support header to a family of tests.

## Test/Build Signals
A good signal is successful CMake configuration plus generation of the listed test targets. Build failures identify missing dependencies or feature-guard problems; runtime failures then belong to the individual source tests registered here.
