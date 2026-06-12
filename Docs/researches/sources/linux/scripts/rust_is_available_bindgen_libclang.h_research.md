# Research: sources/linux/scripts/rust_is_available_bindgen_libclang.h

## Purpose
This tiny header is a probe input for `bindgen`. Its `#pragma message` forces Clang to print the libclang version that bindgen is using.

## Important APIs/Data Structures
The only functional line is `#pragma message("clang version " __clang_version__)`. It also carries an SPDX identifier.

## Control Flow
There is no runtime flow. `rust_is_available.sh` invokes bindgen on this header, captures diagnostic output, and extracts `clang version x.y.z` with `sed`.

## Dependencies
It depends on Clang-compatible preprocessing support and the predefined `__clang_version__` macro. It is meaningful only when processed by bindgen/libclang.

## Integration Points
This file is tightly coupled to `rust_is_available.sh` and its tests, which expect the file name to appear in bindgen command lines and diagnostic examples.

## Risks
If libclang changes the wording or suppression behavior for pragma messages, the availability script may fail to parse the version. The file must stay simple so it does not introduce unrelated bindgen failures.

## Test/Build Signals
A successful probe emits a warning-like diagnostic containing `clang version` and a semantic version. The Python tests fake this output to exercise parser behavior.
