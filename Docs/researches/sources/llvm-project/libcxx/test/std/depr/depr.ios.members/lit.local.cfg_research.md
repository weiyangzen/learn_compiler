# Research: sources/llvm-project/libcxx/test/std/depr/depr.ios.members/lit.local.cfg

## Purpose
This lit local configuration documents local lit setup for deprecated iostream member test configuration. It adds directory-local lit configuration for deprecated iostream member tests and affects how adjacent tests are discovered or gated.

## Important APIs/Data Structures
- The file is intentionally minimal; its key data is the included header or lit configuration declaration.

## Control Flow
Lit evaluates the configuration before running adjacent tests. The file changes test configuration state and has no C++ control flow.

## Dependencies
No C++ headers are included directly; dependencies are limited to lit configuration or consumers that include this file.

## Integration Points
Integrated by LLVM lit as directory-local configuration for the adjacent deprecated iostream member tests.

## Risks
The deprecated aliases must remain ABI/source compatible where enabled, while still being hidden or diagnosed in modes that removed them.

## Test/Build Signals
Success is indirect through lit accepting the local configuration and applying it to adjacent tests.
