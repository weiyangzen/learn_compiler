# Research: sources/llvm-project/lldb/include/lldb/API/SBVariablesOptions.h

## Purpose
`SBVariablesOptions` configures variable retrieval from frames. It controls inclusion of arguments, recognized arguments, locals, statics, synthetics, in-scope filtering, runtime support values, and dynamic value use.

## Important APIs/Data Structures
Methods include validity, getters/setters for each include/filter flag, `GetUseDynamic`, `SetUseDynamic`, pointer operators, `get`, `ref`, and protected construction from internal options. It wraps `std::unique_ptr<VariablesOptionsImpl>`.

## Control Flow
Clients configure options and pass them to `SBFrame::GetVariables`. Frame internals read the private options to decide which variables to collect.

## Dependencies
Includes `SBDefines.h`; uses `DynamicValueType` and private variables option implementation.

## Integration Points
Friend `SBFrame` and `SBTarget` indicate integration with variable collection and target-level defaults or internals.

## Risks
Including synthetic, static, or runtime support values can change output size and performance. Dynamic values may run target code or require runtime support.

## Test/Build Signals
Tests should cover every flag combination, dynamic value modes, in-scope filtering, synthetic/runtime support values, and compatibility with `SBFrame::GetVariables` overloads.
