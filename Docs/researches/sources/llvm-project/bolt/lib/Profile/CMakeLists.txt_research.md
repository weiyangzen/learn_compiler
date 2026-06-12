# Research: sources/llvm-project/bolt/lib/Profile/CMakeLists.txt

## Purpose
This CMake file defines the `LLVMBOLTProfile` library target for BOLT profile support. It groups profile readers, writers, aggregation, heatmap, stale-profile matching, and BAT implementation into a single non-exported LLVM library.

## Important APIs and Data Structures
The primary build API is `add_llvm_library(LLVMBOLTProfile ...)`. Source files listed include `BoltAddressTranslation.cpp`, `DataAggregator.cpp`, `DataReader.cpp`, `Heatmap.cpp`, `StaleProfileMatching.cpp`, `YAMLProfileReader.cpp`, and `YAMLProfileWriter.cpp`.

Build attributes include `NO_EXPORT`, `DISABLE_LLVM_LINK_LLVM_DYLIB`, `LINK_COMPONENTS` for LLVM component dependencies, and `target_link_libraries` for BOLT-private dependencies.

## Control Flow
During CMake configuration, this file declares the profile library and its source compilation units. It links LLVM components `BinaryFormat`, `Demangle`, `MC`, `Support`, and `TransformUtils`, then links privately against `LLVMBOLTCore` and `LLVMBOLTUtils`.

## Dependencies
The target depends on the listed profile source files plus LLVM build infrastructure for `add_llvm_library`. At link time it depends on BOLT core and utility libraries and the specified LLVM components.

## Integration Points
Other BOLT targets can link against `LLVMBOLTProfile` to use profile ingestion, aggregation, YAML, heatmap, stale matching, and BAT features. This build file is the integration point that ensures `DataAggregator.cpp` and `BoltAddressTranslation.cpp` are compiled into the same profile support library.

## Risks
Adding a new profile source file without updating this list would omit it from the library. Removing or changing an LLVM component can produce link failures that only appear on certain build configurations. `DISABLE_LLVM_LINK_LLVM_DYLIB` influences how symbols are resolved in LLVM dylib builds, so changes can affect packaging.

## Test and Build Signals
The main signal is successful CMake generation and compilation/linking of `LLVMBOLTProfile`. Build failures would typically be missing symbols from omitted source files or missing LLVM link components. A useful validation is building profile-related tools or tests that use BAT, aggregation, YAML profile read/write, and heatmap code paths.
