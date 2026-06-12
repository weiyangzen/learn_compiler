# Research: sources/llvm-project/lld/unittests/AsLibAll/CMakeLists.txt

## Purpose
This CMake file registers LLD unit-test targets or subdirectories for LLD-as-library coverage.

## Important APIs/Data Structures
- Targets/subdirectories mentioned: `LLDAsLibAllTests`.
- Linked or generated components include `lldCommon`, `lldCOFF`, `lldELF`, `lldMachO`, `lldMinGW`, `lldWasm`.
- Uses LLVM/lld CMake helper APIs such as `add_lld_tool`, `add_lld_library`, `add_lld_unittests`, `target_link_libraries`, or `add_subdirectory` where present.

## Control Flow
- CMake processes variable setup first, then target creation, then library/link dependency attachment.
- Conditional branches adjust symlink creation, driver forwarding through `llvm-driver`, or target-specific library wiring when options are enabled.

## Dependencies
- Depends on LLVM CMake helper macros and the target libraries named in the file.
- The build assumes referenced lld component libraries have been declared by their subdirectories.

## Integration Points
- Connects source files in this subset to the larger LLVM build graph without exposing runtime APIs itself.
- Target names here are consumed by tests, install rules, symlink generation, and executable/library linkage.

## Risks
- Missing a driver library or generated dependency can produce link-time failures that are not visible from individual source files.
- Changing symlink or target names affects downstream tests and user-facing command names.

## Test/Build Signals
- Build-system signal is successful CMake generation plus Ninja/Make build of the declared targets.
- Relevant declarations found: `LLDAsLibAllTests`.
