# Research: sources/llvm-project/lldb/examples/summaries/unicode_strings.py

## Purpose
This script provides LLDB summary helpers for UTF-8, UTF-16, and UTF-32 string buffers. It converts inferior memory into readable quoted Unicode text.

## Important APIs and Data Structures
The public functions are `utf8_summary`, `utf16_summary`, and `utf32_summary`. They operate on `SBValue` string or pointer data and use LLDB error-aware reads.

## Control Flow
Each function reads bytes or code units from the value according to the target encoding, decodes them into Python text, and returns a display string. Failures produce a safe fallback rather than exposing raw memory.

## Dependencies
The script imports `lldb` and relies on LLDB process memory access, value data extraction, and Python Unicode decoding.

## Integration Points
These functions can be registered as type summaries for project-specific string typedefs or character pointer types. They are independent examples for encoding-aware formatter behavior.

## Risks
Incorrect length assumptions, missing terminators, target endianness, and invalid memory can cause truncated or failed summaries. Python decoder errors need to stay contained because formatters run on display paths.

## Test/Build Signals
Validation should inspect UTF-8, UTF-16, and UTF-32 buffers containing ASCII, non-ASCII, empty, and malformed data. Python compile/import checks cover build-time syntax.
