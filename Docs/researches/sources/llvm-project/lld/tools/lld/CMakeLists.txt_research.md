# Research: sources/llvm-project/lld/tools/lld/CMakeLists.txt

## Purpose
This CMake file builds the monolithic `lld` executable, links all driver libraries into it, and creates common flavor symlinks such as `ld.lld`, `lld-link`, `ld64.lld`, and `wasm-ld`.

## Important APIs/Data Structures
- Targets/subdirectories mentioned: `lld`, `${link}`.
- Linked or generated components include `LLVM_LINK_COMPONENTS`, `lld_target_link_libraries`, `LLVM_DRIVER_TOOLS`, `LLVM_TOOL_LLVM_DRIVER_BUILD`, `lldCommon`, `lldCOFF`, `lldELF`, `lldMachO`, `lldMinGW`, `lldWasm`, `LLVM_DRIVER_HIDDEN_TOOL_ALIASES_lld`.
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
- Relevant declarations found: `lld`, `${link}`.
