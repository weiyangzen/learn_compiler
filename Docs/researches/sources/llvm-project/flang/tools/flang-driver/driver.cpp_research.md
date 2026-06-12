# Research: sources/llvm-project/flang/tools/flang-driver/driver.cpp

## Purpose
Implements the top-level `flang` driver executable, handling command-line expansion, diagnostics, Clang driver integration, assembly-input rejection, and in-process `-fc1` execution.

## Important APIs/Data Structures
Important functions are diagnostic option creation, `executeFC1Tool`, `ExpandResponseFiles`, `rejectAssemblyInputs`, and `main`. It uses Clang driver `Driver`, `Compilation`, `ArgList`, and Flang `CompilerInvocation` option parsing.

## Control Flow
`main` initializes LLVM, expands response files, handles `-fc1` specially by dispatching to `fc1_main`, otherwise builds a Clang-driver compilation, rejects unsupported assembly inputs when needed, executes jobs, and reports diagnostics/status.

## Dependencies
Depends on Clang driver/basic/options libraries, Flang frontend invocation and diagnostic printer, LLVM command-line/init/vfs/host utilities, and target parser support.

## Integration Points
Integrated as the production command-line entry point built by `tools/flang-driver/CMakeLists.txt`. Lit substitutions `%flang` and `%flang_fc1` target this executable.

## Risks
Risks include response-file quoting, behavior divergence from Clang driver conventions, unsupported input type handling, and in-process `-fc1` argument forwarding errors.

## Test/Build Signals
Build signal is `flang` linking with Clang and Flang frontend libraries. Test signal is driver lit coverage for errors, config files, target triples, input types, and `%flang_fc1` invocations.
