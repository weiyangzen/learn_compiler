# Research: sources/llvm-project/compiler-rt/test/dfsan/CMakeLists.txt

This report is based only on `sources/llvm-project/compiler-rt/test/dfsan/CMakeLists.txt`. The file has 28 line(s) and about 938 byte(s).

## Purpose
defines the CMake side of the DFSan compiler-rt test suite, including per-architecture lit site configuration and the check target registration.

## Important APIs/Data Structures
Important CMake entry points are `set`, `darwin_filter_host_archs`, `string`, `get_test_cc_for_arch`, `configure_lit_site_cfg`, `list`, `add_lit_testsuite`. Data variables include suite-specific source/binary directories, supported architecture lists, test dependency lists, and configured lit suite paths.

## Control Flow
CMake iterates over supported architectures, computes config suffixes, invokes `configure_lit_site_cfg`, appends generated suite directories, then registers an `add_lit_testsuite` target with runtime and sanitizer dependencies.

## Dependencies
Depends on compiler-rt CMake helpers, sanitizer common lit dependencies, supported architecture variables, and the runtime targets that must be built before the lit suite runs.

## Integration Points
Feeds generated `lit.site.cfg.py` files into the DFSan tests and exposes a `check-dfsan` style target used by the broader compiler-rt build.

## Risks
Architecture filtering and dependency lists are the main failure modes: missing runtime dependencies cause flaky build order, while wrong suffixes make lit select the wrong target configuration.

## Test/Build Signals
there are no embedded RUN directives; this file is consumed by surrounding CMake/lit or included by peer tests; success is mostly encoded as process exit status or assertions rather than CHECK output. Build signal is CMake configuration plus the generated check target rather than an in-file executable test.
