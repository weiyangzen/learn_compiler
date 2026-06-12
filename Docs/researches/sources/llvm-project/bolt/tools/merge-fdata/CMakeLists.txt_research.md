# Research: sources/llvm-project/bolt/tools/merge-fdata/CMakeLists.txt

## Purpose
This CMake file builds the `merge-fdata` utility for combining BOLT profile files.

## Important APIs/data structures
It sets `LLVM_LINK_COMPONENTS` to `Support`, declares `merge-fdata` with `add_bolt_tool`, depends on `intrinsics_gen`, adds it to the umbrella `bolt` target, and conditionally emits relocations for a runtime meta test.

## Control flow
CMake defines the tool target and then, for Unix non-Apple test builds, adds linker option `--emit-relocs`.

## Dependencies
It depends on LLVM support, BOLT tool CMake helpers, generated intrinsics, and platform linker support for relocation emission in test configurations.

## Integration points
The utility is included in the BOLT tools tree and supports tests that merge instrumentation/profile outputs.

## Risks
The conditional linker option is platform-specific; applying it in unsupported environments would break links.

## Test/build signals
Successful build produces `merge-fdata`, and test-enabled Unix non-Apple builds should include relocation records for the meta test.
