# Research: sources/llvm-project/lldb/source/Expression/UtilityFunction.cpp

## Purpose

`UtilityFunction.cpp` represents helper functions compiled by LLDB for internal use and creates callable wrappers for them. It stores the function source/name, removes its JIT module on destruction, and lazily builds a `FunctionCaller` for invoking the utility function in the inferior.

## Important APIs and Data Structures

- `UtilityFunction::UtilityFunction()` records the full translation-unit text and function name.
- `UtilityFunction::~UtilityFunction()` removes the JIT module from the target image list if the process is still available.
- `UtilityFunction::MakeFunctionCaller()` creates or reuses `m_caller_up` for a given return type, argument list, and thread.
- Important state includes `m_execution_unit_sp`, `m_jit_module_wp`, `m_jit_process_wp`, `m_function_text`, `m_function_name`, and `m_caller_up`.

## Control Flow

`MakeFunctionCaller()` returns the cached caller when present. Otherwise it requires a live process captured from the JIT process weak pointer and verifies the process is stopped because wrapper compilation/insertion may allocate memory. It creates an implementation address from `StartAddress()`, asks the target for a language-appropriate function caller, compiles the wrapper, writes the wrapper into the target, and caches it. Diagnostics are converted into `Status` errors on compile or insertion failure.

## Dependencies

The file depends on `Expression`, `FunctionCaller`, `IRExecutionUnit`, `Module`, `ExecutionContext`, `Process`, `Target`, `CompilerType`, `ValueList`, `StateAsCString`, diagnostics, and target language-specific function-caller factories.

## Integration Points

Utility functions are used by LLDB expression and language runtimes when debugger-generated helper code must be compiled and invoked. The created `FunctionCaller` integrates with target execution, wrapper insertion, and normal expression diagnostics. JIT module cleanup integrates with target image management.

## Risks

The cached caller ignores later calls with different return or argument types, and the file explicitly notes this as a FIXME. Creating wrappers while the process is not stopped is rejected, so callers must arrange execution state. If the JIT process weak pointer has expired or wrapper insertion fails, utility calls cannot proceed.

## Test/Build Signals

Build signals include successful compilation with `FunctionCaller` and target factory APIs. Runtime signals include utility helper compilation, wrapper insertion, repeated `MakeFunctionCaller()` cache reuse, stopped-process enforcement, meaningful compile/setup diagnostics, and JIT module removal when utility functions are destroyed.
