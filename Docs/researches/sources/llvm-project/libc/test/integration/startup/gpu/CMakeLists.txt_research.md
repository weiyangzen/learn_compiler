# Research: sources/llvm-project/libc/test/integration/startup/gpu/CMakeLists.txt

## Purpose
Registers GPU startup integration tests covering argv/env handling, init/fini arrays, and loader RPC behavior.

## Important APIs/data structures
Uses `add_custom_target`, `add_dependencies`, and `add_integration_test` with GPU `LOADER_ARGS` for grid/thread dimensions and AMDGPU wavefront options.

## Control flow
Creates `libc-startup-tests`, adds args, RPC, init/fini, interface, stream, and divergence tests, then conditionally registers lane tests for AMDGPU wavefront 32/64 or a generic 32-thread variant.

## Dependencies
RPC tests depend on GPU utilities and RPC client support; lane variants depend on target architecture flags.

## Integration points
Connects device startup tests to the GPU loader and host/device RPC services.

## Risks
Runtime behavior depends on loader support, target architecture, and exact thread/block dimensions.

## Test/build signals
Build configuration should expose startup RPC tests with specified loader arguments and AMDGPU compile options where applicable.
