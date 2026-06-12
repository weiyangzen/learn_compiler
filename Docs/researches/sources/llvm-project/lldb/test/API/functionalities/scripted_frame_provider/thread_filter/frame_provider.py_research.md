# Research: sources/llvm-project/lldb/test/API/functionalities/scripted_frame_provider/thread_filter/frame_provider.py

## Purpose
Python scripted LLDB plugin fixture for `scripted_frame_provider / thread_filter`. It supplies callback objects that the tests import or instantiate through LLDB command/API paths.

## Important APIs/Data Structures
- Classes: `PrefixedFrame`, `EvenThreadProvider`, `OddThreadProvider`, `UpperCaseProvider`
- Script/callback methods: `get_id`, `get_pc`, `get_function_name`, `is_artificial`, `is_hidden`, `get_register_context`, `applies_to_thread`, `get_description`, `get_frame_at_index`
- LLDB Python API symbols used: `lldb.plugins`, `lldb.SBStructuredData`

## Control Flow
- LLDB calls into the scripted object through well-known plugin callbacks, so object construction and callback return values form the observable control flow.

## Dependencies
- Imports: `import lldb`, `from lldb.plugins.scripted_process import ScriptedFrame`, `from lldb.plugins.scripted_frame_provider import ScriptedFrameProvider`
- Decorators/conditions: `@staticmethod`
- Depends on LLDB scripted plugin base classes: `ScriptedFrame`, `ScriptedFrameProvider`

## Integration Points
- Loaded through `command script import`, scripted process launch metadata, or LLDB plugin registration in the related tests.

## Risks
- Thread timing and selected-thread state can make failures order-dependent.
- Scripted plugin callbacks must match LLDB expectations exactly; missing or malformed returns usually fail at runtime.

## Test and Build Signals
- Validated indirectly when the owning LLDB API test imports or uses this module successfully.
