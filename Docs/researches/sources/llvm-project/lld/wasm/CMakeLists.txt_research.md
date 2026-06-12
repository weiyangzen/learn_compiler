# Research: sources/llvm-project/lld/wasm/CMakeLists.txt

## Purpose
This CMake file defines the `lldWasm` library, generates the wasm option parser from `Options.td`, and lists the WebAssembly linker implementation translation units.

## Important APIs/Data Structures
- Targets/subdirectories mentioned: `lldWasm`.
- Linked or generated components include `LLVM_TARGET_DEFINITIONS`, `WasmOptionsTableGen`, `lldWasm`, `LLVM_TARGETS_TO_BUILD`, `lldCommon`, `intrinsics_gen`.
- Uses LLVM/lld CMake helper APIs such as `add_lld_tool`, `add_lld_library`, `add_lld_unittests`, `target_link_libraries`, or `add_subdirectory` where present.

## Control Flow
- CMake processes variable setup first, then target creation, then library/link dependency attachment.
- Conditional branches adjust symlink creation, driver forwarding through `llvm-driver`, or target-specific library wiring when options are enabled.

## Dependencies
- Depends on LLVM CMake helper macros and the target libraries named in the file.
- For generated wasm options, the build depends on TableGen output before compiling the wasm driver library.

## Integration Points
- Connects source files in this subset to the larger LLVM build graph without exposing runtime APIs itself.
- Target names here are consumed by tests, install rules, symlink generation, and executable/library linkage.

## Risks
- Missing a driver library or generated dependency can produce link-time failures that are not visible from individual source files.
- Changing symlink or target names affects downstream tests and user-facing command names.

## Test/Build Signals
- Build-system signal is successful CMake generation plus Ninja/Make build of the declared targets.
- Relevant declarations found: `lldWasm`.
