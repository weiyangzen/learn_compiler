# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/not-null-terminated-result-memcpy-safe-cxx.cpp

## Purpose
This C++ test covers `bugprone-not-null-terminated-result` for narrow-character `memcpy` and `memcpy_s` when safe functions are available in a C++ fixture.

## Important APIs and Data Structures
Important APIs include `memcpy`, `memcpy_s`, `strlen`, `strcpy`, `strcpy_s`, `strncpy_s`, `malloc`, `std::string::size`, and `std::string::data`. Destination storage includes arrays, pointer parameters, and dynamically allocated buffers.

## Control Flow
The control flow is organized into destination-array and length sections for both unsafe and safe copy APIs. Bad full-length copies are replaced with string-copy calls, partial copies with bounded-copy calls, and destination arrays or allocations are expanded where needed.

## Dependencies
It depends on `not-null-terminated-result-cxx.h`, C++11-or-later mode, and Annex K feature macros.

## Integration Points
It integrates the checker with C++ declarations, `std::string` source expressions, C-style allocation fix-its, and C++ overload forms of safe-copy functions.

## Risks
Risks include mismatching C and C++ safe-function signatures, producing the wrong destination size argument, or missing the dynamically allocated `src.size()` case.

## Test/Build Signals
Signals are expected diagnostics for every bad `memcpy`/`memcpy_s` and `CHECK-FIXES` showing array size, allocation size, and replacement call updates.
