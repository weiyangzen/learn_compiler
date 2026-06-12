# Research: sources/llvm-project/lldb/tools/lldb-rpc/LLDBRPCHeaders.cmake

## Purpose
This CMake module creates derived public headers for the LLDB RPC framework and preprocesses them for framework packaging.

## Important APIs/Data Structures
Important variables are `derived_headers_location`, `original_headers_location`, `headers_to_process`, `generated_headers_to_process`, `public_headers`, and `preprocessed_headers`. The helper function `FixIncludePaths` wraps `framework-header-fix.py`.

## Control Flow
The module converts staged LLDB headers with `convert-lldb-header-to-rpc-header.py`, handles generated `SBLanguages.h`, creates `copy-aux-rpc-headers`, fixes include paths into parked headers, and defines `liblldbrpc-headers`.

## Dependencies
Dependencies include staged LLDB headers, generated enum headers, Python scripts, `Python3_EXECUTABLE`, optional `unifdef`, and `liblldb-header-staging`.

## Integration Points
The resulting parked headers are consumed by the lldb-rpc framework/library packaging path.

## Risks
Header conversion is script-driven and can drift from source header conventions. Dependencies on staged/generated headers make ordering important.

## Test/Build Signals
Signals are creation of derived headers, successful `copy-aux-rpc-headers`, successful `liblldbrpc-headers`, and compile checks against the generated public headers.
