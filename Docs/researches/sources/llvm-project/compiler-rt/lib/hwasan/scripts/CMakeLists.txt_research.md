# Research: sources/llvm-project/compiler-rt/lib/hwasan/scripts/CMakeLists.txt

## Purpose

`hwasan/scripts/CMakeLists.txt` registers the `hwasan_symbolize` helper script with the compiler-rt build and makes the HWASan runtime target depend on it.

## Important APIs and Data Structures

The file uses the CMake helper `add_compiler_rt_script(hwasan_symbolize)` and adds `add_dependencies(hwasan hwasan_symbolize)`.

## Control Flow

During CMake generation, the script target is created. During build scheduling, the `hwasan` target depends on that script target so the symbolization tool is available when the runtime component is built or installed.

## Dependencies

The file depends on compiler-rt's CMake helper macros and the sibling `hwasan_symbolize` script.

## Integration Points

This connects the offline HWASan symbolizer into the broader HWASan runtime component. Packaging or install rules driven by compiler-rt scripts can pick it up through the registered script target.

## Risks

The file is small, but target naming is significant. If `hwasan_symbolize` is renamed or the dependency target changes, builds may omit the script or create a stale dependency.

## Test/Build Signals

Signals include successful CMake configuration, a generated `hwasan_symbolize` script target, and the `hwasan` target building with that dependency satisfied.
