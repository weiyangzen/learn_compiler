# Research: sources/llvm-project/compiler-rt/lib/asan/scripts/CMakeLists.txt

## Purpose
`scripts/CMakeLists.txt` wires ASan helper scripts into the compiler-rt build for Android targets.

## Important APIs/Data Structures
- The only build logic is an `if(ANDROID)` block.
- `add_compiler_rt_script(asan_device_setup)` registers the script artifact.
- `add_dependencies(asan asan_device_setup)` makes the ASan target depend on the script target.

## Control Flow
When configuring for Android, CMake adds `asan_device_setup` as a compiler-rt script and ensures it is built or staged before the `asan` target completes. Non-Android builds skip the file's logic.

## Dependencies
The file depends on compiler-rt CMake helper `add_compiler_rt_script` and the presence of the `asan` build target.

## Integration Points
- Integrates the adjacent `asan_device_setup` shell script into Android compiler-rt installations.
- Keeps host/non-Android ASan builds free of Android device setup artifacts.

## Risks
- If the `asan` target name or compiler-rt script helper changes, this dependency will fail at configure time.
- Android-only gating means tests for the script target must configure an Android build.

## Test/Build Signals
- Android compiler-rt builds should include an `asan_device_setup` script artifact.
- Non-Android builds should not attempt to add the script target.
- CMake configure should fail clearly if the helper or target is unavailable.
