# Research: sources/llvm-project/lldb/source/Expression/ExpressionParser.cpp

## Purpose
`ExpressionParser.cpp` implements common parser execution preparation logic and runs static initializers emitted into an expression JIT unit.

## Important APIs/Data Structures
- `ExpressionParser::PrepareForExecution` wraps subclass `DoPrepareForExecution` and conditionally runs static initializers.
- `ExpressionParser::RunStaticInitializers` obtains initializer addresses from `IRExecutionUnit` and executes them with `ThreadPlanCallFunction`.
- `DiagnosticManager` captures execution errors from initializer thread plans.
- `EvaluateExpressionOptions` controls thread-plan execution settings.

## Control Flow
`PrepareForExecution` delegates compilation/JIT setup to `DoPrepareForExecution`. If that succeeds and the execution context has both process and thread scope, it calls `RunStaticInitializers`. Initializer execution validates the execution unit and thread scope, asks the unit for `llvm.global_ctors` functions, constructs a call-function thread plan for each address, and runs the plan. Any non-completed result is converted to a setup error status with diagnostics.

## Dependencies
The file depends on `ExpressionParser.h`, `DiagnosticManager`, `IRExecutionUnit`, `ExecutionContext`, and `ThreadPlanCallFunction`.

## Integration Points
Concrete expression parsers inherit this behavior when preparing expressions for interpretation or JIT execution. `IRExecutionUnit::GetStaticInitializers` supplies initializer addresses. Process/thread execution infrastructure runs those functions before the expression entry point is considered ready.

## Risks
Static initializers require a valid stopped thread; contexts without thread scope skip this path. A null execution unit is a setup error. Initializer failures abort preparation, so diagnostics must be preserved. Running target code as part of preparation can have side effects before the user expression itself executes.

## Test/Build Signals
Tests should cover expressions with static local/global constructors, missing thread scope, failing initializer calls, null execution-unit error paths, and execution-policy interactions. Build signals track `ThreadPlanCallFunction`, `IRExecutionUnit`, and `ExecutionContext` API changes.
