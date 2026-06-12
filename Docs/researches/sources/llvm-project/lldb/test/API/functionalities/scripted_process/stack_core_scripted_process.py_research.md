# Research: sources/llvm-project/lldb/test/API/functionalities/scripted_process/stack_core_scripted_process.py

## Purpose
Python scripted LLDB plugin fixture for `scripted_process`. It supplies callback objects that the tests import or instantiate through LLDB command/API paths.

## Important APIs/Data Structures
- Classes: `StackCoreScriptedProcess`, `StackCoreScriptedThread`
- Script/callback methods: `get_module_with_name`, `get_memory_region_containing_address`, `read_memory_at_address`, `get_loaded_images`, `get_process_id`, `should_stop`, `is_alive`, `get_scripted_thread_plugin`, `get_thread_id`, `get_name`, `get_stop_reason`, `get_register_context`, `__lldb_init_module`
- LLDB Python API symbols used: `lldb.plugins`, `lldb.SBExecutionContext`, `lldb.SBStructuredData`, `lldb.eStructuredDataTypeInteger`, `lldb.eStructuredDataTypeString`, `lldb.eStructuredDataTypeArray`, `lldb.eStructuredDataTypeDictionary`, `lldb.SBMemoryRegionInfo`, `lldb.SBError`, `lldb.SBData`, `lldb.eStopReasonInvalid`, `lldb.eStopReasonNone`

## Control Flow
- LLDB calls into the scripted object through well-known plugin callbacks, so object construction and callback return values form the observable control flow.

## Dependencies
- Imports: `import os, json, struct, signal`, `from typing import Any, Dict`, `import lldb`, `from lldb.plugins.scripted_process import ScriptedProcess`, `from lldb.plugins.scripted_process import ScriptedThread`
- Depends on LLDB scripted plugin base classes: `ScriptedProcess`, `ScriptedThread`

## Integration Points
- Loaded through `command script import`, scripted process launch metadata, or LLDB plugin registration in the related tests.

## Risks
- Thread timing and selected-thread state can make failures order-dependent.
- Scripted plugin callbacks must match LLDB expectations exactly; missing or malformed returns usually fail at runtime.

## Test and Build Signals
- Validated indirectly when the owning LLDB API test imports or uses this module successfully.
