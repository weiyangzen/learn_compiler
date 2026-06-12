# Research: sources/llvm-project/lldb/tools/intel-features/README.txt

## Purpose

`README.txt` documents the Intel hardware-feature CLI plugin concept for LLDB and how users build/load the shared library.

## Important APIs and Data Structures

- Describes `lldbIntelFeatures` as a shared library loaded with `plugin load`.
- Identifies `cli-wrapper.cpp` as the aggregate initializer and feature-specific wrappers such as MPX.
- Documents `LLDB_BUILD_INTEL_MPX` as the MPX build toggle.

## Control Flow

Users build LLDB with relevant CMake flags, get a shared library containing selected feature command wrappers, then load it from the LLDB CLI to register commands.

## Dependencies

Depends on the surrounding CMake files and feature wrapper sources staying aligned with the documented names and options.

## Integration Points

Serves as operator documentation for `tools/intel-features` and points users to feature-specific README files for command details.

## Risks

The text mentions Intel Processor Trace although the listed build currently includes MPX only. It also says the MPX flag defaults ON while wording says the feature is excluded, which is contradictory.

## Test and Build Signals

Documentation signals include users being able to follow the build/load instructions and find feature-specific wrappers. Build signals are plugin library creation with the documented name.
