# Research: sources/llvm-project/lldb/unittests/TestingSupport/Host/CMakeLists.txt

## Purpose
This CMake file builds host-specific testing helpers for LLDB unit tests.

## Important APIs/Data Structures
The declared target is `lldbHostHelpers`, with `SocketTestUtilities.cpp` as its source. It links `lldbHost`, `LLVMTestingSupport`, and `llvm_gtest`.

## Control Flow
The directory is excluded from the default build, then `add_lldb_library` registers the helper library and its link dependencies.

## Dependencies
This file depends on the LLDB CMake helper `add_lldb_library` and the existence of the host/socket implementation dependencies provided by `lldbHost`.

## Integration Points
Socket and host-related LLDB unit tests can link this helper target instead of duplicating socket-pair and host capability setup logic.

## Risks
Only socket helpers are compiled here; header-only helpers in the same directory rely on consumers to include them directly. Incorrect link dependencies would appear in tests using socket utilities.

## Test/Build Signals
Build failures indicate missing host libraries, test support libraries, or platform-specific socket dependencies.
