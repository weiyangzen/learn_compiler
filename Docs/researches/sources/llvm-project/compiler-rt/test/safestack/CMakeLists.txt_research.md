# Research: sources/llvm-project/compiler-rt/test/safestack/CMakeLists.txt

## Purpose
This CMake test driver wires the SafeStack test suite into compiler-rt builds, selects supported architectures, and emits lit configuration files.

## Important APIs/Data Structures
Important CMake commands/macros include `set`, `list`, `macro`, `if`, `endif`, `configure_lit_site_cfg`, `endmacro`, `foreach`, `get_test_cc_for_arch`, `add_safestack_testsuite`, `endforeach`, `add_lit_testsuite`. These form the build-side API for registering this test subtree.

## Control Flow
Control flow is declarative CMake evaluation: variables are set, supported runtimes are checked, site configuration files are generated, and lit suites or dependencies are registered when prerequisites are present.

## Dependencies
dependencies are expressed through the compiler-rt lit/CMake harness and platform libc/runtime availability.

## Integration Points
Integrates with compiler-rt CMake by registering the SafeStack lit suite, generated configs, architecture lists, and runtime dependencies.

## Risks
the main risk is silent drift between harness configuration and the runtime/library behavior being asserted

## Test/Build Signals
CMake registration commands observed: `set`, `list`, `macro`, `if`, `endif`, `configure_lit_site_cfg`, `endmacro`, `foreach`, and 4 more
