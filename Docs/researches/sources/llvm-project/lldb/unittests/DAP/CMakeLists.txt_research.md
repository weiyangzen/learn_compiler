# Research: sources/llvm-project/lldb/unittests/DAP/CMakeLists.txt

## Purpose
This CMake file defines the `DAPTests` LLDB unit-test target and registers the YAML inputs needed by DAP tests that load a Linux executable and core file. It is the build integration point for all DAP unit test sources in this directory.

## Important APIs/data structures
The main build APIs are `add_lldb_unittest`, `LINK_COMPONENTS`, `LINK_LIBS`, `SBAPITEST`, and `add_unittest_inputs`. The `test_inputs` list includes `linux-x86_64.out.yaml` and `linux-x86_64.core.yaml`.

## Control flow
CMake collects the listed `.cpp` files into `DAPTests`, marks the target as using SB API test support, links LLVM Support plus LLDB DAP/Host/Utility/liblldb libraries, then declares YAML input files for test runtime discovery.

## Dependencies
The target depends on `lldbDAP`, `lldbHost`, `lldbUtility`, `lldbUtilityHelpers`, `LLVMTestingSupport`, and `liblldb`. The source list also depends on nested handler tests under `Handler/`.

## Integration points
This file integrates protocol serialization tests, transport harness tests, request-handler tests, FIFO tests, variable-storage tests, and YAML-backed core-loading tests into the LLDB unit-test build. Adding a new DAP unit source normally requires adding it here.

## Risks
If a source is omitted here, it may compile locally only when built ad hoc and will not run in normal LLDB unit-test configurations. If input registration changes, tests using `TestFile::fromYamlFile` may fail at runtime despite compiling.

## Test/build signals
A successful `DAPTests` target build signals that the DAP test suite has all declared libraries and input files. Link failures point to missing LLDB component dependencies; runtime file-not-found failures point to `add_unittest_inputs` or filename drift.
