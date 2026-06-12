# Research: sources/llvm-project/libc/test/src/stdlib/CMakeLists.txt

## Purpose
`sources/llvm-project/libc/test/src/stdlib/CMakeLists.txt` defines the LLVM libc `stdlib` test suite and maps each test source or shared test header to concrete CMake targets. It is the build manifest for conversion, arithmetic, sorting, allocation, termination, random, and multibyte tests in this directory.

## Important APIs/Data Structures
The important CMake APIs are `add_custom_target(libc-stdlib-tests)`, `add_libc_test`, `add_fp_unittest`, `add_header_library`, and `libc_set_definition`. The file also defines helper targets such as `.atoi_test_support`, `.strtol_test_support`, and `.strfrom_test_support`.

## Control Flow
CMake first creates the suite target, then declares always-built tests for numeric conversion, integer parsing, `strfrom*`, base-64 helpers, abs/div/sort/search/random/multibyte routines, and memory alignment. It conditionally adds reduced-precision compile options for `strfrom*`, gates process-termination tests behind `LLVM_LIBC_FULL_BUILD`, and gates `malloc_test` to baremetal or GPU targets except NVPTX.

## Dependencies
Dependencies are all declared target-by-target: libc source targets such as `libc.src.stdlib.strtod`, header proxy targets such as `libc.hdr.types.div_t`, errno/fenv helpers, and unit-test support targets. The file also depends on configuration variables including `LIBC_CONF_PRINTF_FLOAT_TO_STR_USE_DYADIC_FLOAT`, `LIBC_CONF_PRINTF_FLOAT_TO_STR_USE_FLOAT320`, target OS/architecture flags, and `LLVM_LIBC_FULL_BUILD`.

## Integration Points
This file is the integration point between the source-level tests and the LLVM libc build graph. It decides which tests enter `libc-stdlib-tests`, which helpers are shared across wrappers, and which targets are unit-test-only or hermetic-only.

## Risks
Risks include silent coverage loss from configuration gates, dependency drift when a test starts using a helper not listed in `DEPENDS`, and target-name mismatches for shared header libraries. The full-build and malloc gates are especially important because tests using `EXPECT_EXITS`, `EXPECT_DEATH`, or in-tree allocation are not universally valid.

## Test/Build Signals
Build signals are successful CMake generation of `libc-stdlib-tests`, correct expansion of each `add_libc_test` or `add_fp_unittest`, and no missing dependency targets. Test signals are the individual test executables appearing only under their intended configuration gates and linking the libc implementation under test rather than system libc.
