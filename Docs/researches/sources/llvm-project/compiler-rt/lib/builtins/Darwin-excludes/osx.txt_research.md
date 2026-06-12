# Research: sources/llvm-project/compiler-rt/lib/builtins/Darwin-excludes/osx.txt

## Purpose
This generic macOS Darwin exclusion manifest removes Apple versioning and selected TF/trampoline builtins from macOS builtins slices.

## Important APIs/Data Structures
The list contains `apple_versioning`, TF arithmetic helpers `addtf3`, `divtf3`, `multf3`, `powitf2`, `subtf3`, and `trampoline_setup`.

## Control Flow
There is no execution flow. The Darwin builtins build applies the list as a generic macOS symbol filter.

## Dependencies
It depends on Darwin builtins filtering and macOS platform support for the excluded routines.

## Integration Points
It combines with architecture-specific manifests such as `osx-i386.txt` when building Apple builtins archives.

## Risks
Because this is a generic macOS list, edits can affect multiple macOS architectures. Symbol availability must be checked across deployment targets before changes.

## Test/Build Signals
macOS builtins archives should omit these generic exclusions, and CMake should reconfigure on manifest changes.
