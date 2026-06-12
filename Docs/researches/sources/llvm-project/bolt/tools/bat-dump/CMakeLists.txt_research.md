# Research: sources/llvm-project/bolt/tools/bat-dump/CMakeLists.txt

## Purpose
This CMake file builds the `llvm-bat-dump` utility for inspecting BOLT Address Translation tables.

## Important APIs/data structures
It sets `LLVM_LINK_COMPONENTS` to `Object` and `Support`, uses `add_bolt_executable`, disables dylib LLVM linking, and links `LLVMBOLTProfile`.

## Control flow
CMake records link components, declares the executable from `bat-dump.cpp`, then adds private BOLT profile linkage.

## Dependencies
It depends on BOLT CMake helper `add_bolt_executable`, LLVM object/support libraries, and `LLVMBOLTProfile`.

## Integration points
The target integrates with the BOLT build but is not declared via `add_bolt_tool`; it produces a standalone dump utility.

## Risks
Missing `LLVMBOLTProfile` would break access to `BoltAddressTranslation`. Dylib-link settings must match the surrounding BOLT tools.

## Test/build signals
The expected build signal is a linkable `llvm-bat-dump` executable.
