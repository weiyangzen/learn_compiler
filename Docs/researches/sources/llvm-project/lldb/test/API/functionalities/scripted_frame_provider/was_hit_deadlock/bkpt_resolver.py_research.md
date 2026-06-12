# Research: sources/llvm-project/lldb/test/API/functionalities/scripted_frame_provider/was_hit_deadlock/bkpt_resolver.py

## Purpose
Python support module for the `scripted_frame_provider / was_hit_deadlock` LLDB API test. It provides local behavior consumed by the test harness or LLDB scripting interface.

## Important APIs/Data Structures
- Classes: `ExprEvalResolver`
- Script/callback methods: `__callback__`, `get_short_help`, `was_hit`
- LLDB Python API symbols used: `lldb.eSymbolTypeCode`, `lldb.SBExpressionOptions`, `lldb.LLDB_INVALID_BREAK_ID`

## Control Flow
- Control flow is direct: imported helpers are invoked by adjacent test code or by LLDB script loading.

## Dependencies
- Imports: `import lldb`

## Integration Points
- Loaded through `command script import`, scripted process launch metadata, or LLDB plugin registration in the related tests.

## Risks
- Thread timing and selected-thread state can make failures order-dependent.
- Scripted plugin callbacks must match LLDB expectations exactly; missing or malformed returns usually fail at runtime.
- The test intentionally stresses breakpoint/frame-provider reentrancy, so lock ordering regressions are a primary risk.

## Test and Build Signals
- Validated indirectly when the owning LLDB API test imports or uses this module successfully.
