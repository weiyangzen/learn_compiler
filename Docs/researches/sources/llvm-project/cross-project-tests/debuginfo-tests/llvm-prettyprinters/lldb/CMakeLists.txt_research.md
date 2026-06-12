# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/llvm-prettyprinters/lldb/CMakeLists.txt

## Purpose
LLVM pretty-printer CMake configuration for LLDB formatter tests. It defines shared compile/link settings for LLDB pretty-printer executables and registers the concrete LLVM support formatter test binaries that the surrounding lit/CMake infrastructure can build and run.

## Important APIs/Data Structures
- `lldb-formatter-test-settings` is an `INTERFACE` library carrying common dependencies and compile options.
- `target_link_libraries(... LLVMSupport)` connects formatter test binaries to LLVM support types.
- `target_compile_options(... -g -O0 -U_FORTIFY_SOURCE)` forces debuggable, unoptimized binaries and removes a fortify setting incompatible with `-O0`.
- `add_lldb_test(target source)` is a CMake macro that creates an executable and applies the shared formatter-test settings.
- `LLDB_FORMATTER_TESTS` lists the registered LLDB formatter test targets and is exported to the parent scope.

## Control Flow
- CMake first creates the interface library and attaches link/compile requirements to it.
- The `add_lldb_test` macro is then defined and invoked for `arrayref.cpp`, `expected.cpp`, `pointer-int-pair.cpp`, and `pointer-union.cpp`.
- The final `set(... PARENT_SCOPE)` publishes the target list for higher-level test orchestration.

## Dependencies
- Depends on the CMake target `LLVMSupport`.
- Depends on the listed source files existing beside this configuration.
- Depends on the parent build/test configuration consuming `LLDB_FORMATTER_TESTS`.

## Integration Points
- Integrated with debugger pretty-printer tests and CMake/lit configuration for LLVM support display.
- Provides build targets that LLDB formatter tests can launch under the debugger to inspect LLVM container rendering.

## Risks
- Pretty-printer expectations can become stale when LLVM/MLIR container internals change.
- Omitting `-g` or changing optimization settings can make formatter tests fail because debugger-visible state changes.
- The exported target list must stay in sync with the actual `add_lldb_test` invocations.

## Test/Build Signals
- Build signal is successful creation of the four `check-lldb-llvm-support-*` executable targets.
- Test signal is parent-scope discovery of `LLDB_FORMATTER_TESTS` and successful LLDB formatter execution against those binaries.
