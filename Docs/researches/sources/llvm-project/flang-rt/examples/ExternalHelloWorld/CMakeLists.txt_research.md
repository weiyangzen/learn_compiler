# Research: sources/llvm-project/flang-rt/examples/ExternalHelloWorld/CMakeLists.txt

## Purpose

`ExternalHelloWorld/CMakeLists.txt` defines a manually written C++ example that calls the Flang runtime I/O API and links it against the default Flang runtime library.

## Important APIs/Data Structures

- `add_llvm_example(external-hello-world external-hello.cpp)` creates the example executable target.
- `target_link_libraries(... flang_rt.runtime.default)` links the runtime.

## Control Flow

CMake creates the example target from `external-hello.cpp`, then attaches the default Flang runtime target as a private dependency. A comment notes it is not run by default because it requires input.

## Dependencies

It depends on LLVM's `add_llvm_example` helper and the runtime target alias `flang_rt.runtime.default` created by the runtime library CMake files through `add_flangrt_library`.

## Integration Points

The example is built through the parent examples directory when `LLVM_INCLUDE_EXAMPLES` is enabled. It validates that external C++ code can include Flang runtime headers and link the public runtime target.

## Risks

The target is interactive, so adding it to automated test execution would hang or require input handling. Link failures may indicate runtime target alias changes.

## Test/Build Signals

A successful examples build should produce `external-hello-world` linked with `flang_rt.runtime.default`; it is not expected to run unattended.
