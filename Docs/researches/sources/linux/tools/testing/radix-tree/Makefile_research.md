# Research: sources/linux/tools/testing/radix-tree/Makefile

## Purpose
This Makefile builds the userspace radix-tree, XArray, IDR/IDA, multiorder, and maple-tree test binaries. It collects local test objects with shared test harness objects and generated headers.

## Important APIs/Data Structures
- `TARGETS` names the binaries: `main`, `idr-test`, `multiorder`, `xarray`, and `maple`.
- `CORE_OFILES` groups shared support objects plus `xarray.o`, `maple.o`, and `test.o`.
- `OFILES` lists the objects linked into the comprehensive `main` test binary, including regression tests, tag checks, iteration checks, IDR tests, and benchmark support.
- Pattern prerequisites bind object files to `$(SHARED_DEPS)` and local headers.

## Control Flow
The default `targets` rule first requires generated headers, then builds all targets. `main` links all test objects. Standalone targets link their own object plus core support as needed. `clean` removes binaries, objects, generated local copies, and generated headers.

## Dependencies
The Makefile includes `../shared/shared.mk`, which supplies common userspace kernel-test build rules, generated-header rules, and shared object definitions. It references kernel library tests through `../../../lib/test_xarray.c` and `../../../lib/test_ida.c`.

## Integration Points
This file is the build integration point for the radix-tree userspace harness. `idr-test.o` depends on the kernel's `test_ida.c` because `idr-test.c` includes that source directly. The generated `map-shift.h` and `bit-length.h` headers parameterize radix-tree layout assumptions used by local tests.

## Risks
Because `main` links many objects, changes to a test object's weak `main()` or included kernel test files can create duplicate symbol or ordering issues. The direct source dependency on kernel library tests means upstream changes to `test_xarray.c` or `test_ida.c` can break this directory even when local files are unchanged. Clean removes generated files by glob, so generated output must stay under `generated/`.

## Test/Build Signals
`make targets` in this directory should produce all five binaries. `make clean` should remove binaries and local generated artifacts. A successful `main` link verifies all listed object dependencies and shared harness rules are compatible.
