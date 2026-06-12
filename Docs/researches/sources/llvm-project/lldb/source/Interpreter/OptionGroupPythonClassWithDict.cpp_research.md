# Research: sources/llvm-project/lldb/source/Interpreter/OptionGroupPythonClassWithDict.cpp

## Purpose
This file implements an option group for scripted extension points that take a Python class or function plus optional structured key/value data.

## Important APIs/Data Structures
The constructor creates four option definitions: `script-class`, `structured-data-key`, `structured-data-value`, and `python-function`. State includes `m_name`, `m_current_key`, `m_dict_sp`, usage text buffers, and `m_required_options`.

## Control Flow
Construction customizes usage text for the scripted feature being configured and marks required options from `m_required_options`. Parsing class/function options stores the name. Parsing a key creates a dictionary if needed and records a pending key. Parsing a value converts the string to integer, float, boolean, or string and stores it under the pending key. Finish validation fails if a key was supplied without a value.

## Dependencies
The implementation depends on `OptionParser`, `StructuredData::Dictionary`, LLVM numeric conversion helpers, `Status`, and option metadata from the header.

## Integration Points
Scripted breakpoints, scripted processes, scripted thread plans, or other Python-backed features can use this group to collect implementation class/function names and structured initialization data.

## Risks
Key/value pairing is order-sensitive: a second key before a value is an error, and a value without a key is an error. Numeric conversion stores unsigned integers for non-negative integer strings and signed integers for negative strings, so consumers must tolerate mixed numeric types. Empty value strings clear the pending key without adding data.

## Test/Build Signals
Tests should cover class vs function modes, required option combinations, multiple key/value pairs, missing key/value errors, and typed conversion into structured data. Build signals include structured data and option metadata API compatibility.
