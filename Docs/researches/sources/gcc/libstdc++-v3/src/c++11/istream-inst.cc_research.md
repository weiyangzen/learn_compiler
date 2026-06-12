# Research: sources/gcc/libstdc++-v3/src/c++11/istream-inst.cc

## Purpose
This file emits explicit instantiations for `basic_istream` functionality, extractor overloads, manipulators, and numeric extraction helpers for narrow and optional wide streams.

## Important APIs/Data Structures
Important symbols include `basic_istream<char>`, `ws`, character and character-pointer extractor overloads, `_Set*` manipulator extractors, and `istream::_M_extract` instantiations for integral, floating, boolean, and pointer types. The wide-character branch mirrors these definitions for `wistream`.

## Control Flow
There is no runtime logic in this file; it only forces template emission. The deprecated pointer extractors and long-double compatibility aliases are the main compile-time branches.

## Dependencies
It includes `<istream>` and `<iomanip>`, depends on `_GLIBCXX_USE_WCHAR_T` and `_GLIBCXX_USE_LONG_LONG`, and conditionally emits legacy compatibility aliases when `_GLIBCXX_LONG_DOUBLE_COMPAT` is enabled.

## Integration Points
These instantiations back the formatted extraction machinery used across all standard input streams. The alias section keeps older long-double manglings resolvable for ABI compatibility.

## Risks
Because this file exposes many overloads, ABI drift or missing deprecated symbols can cause subtle link failures for older binaries. The compatibility aliases are especially sensitive because they hardcode mangled names.

## Test/Build Signals
Useful signals include linkage of formatted extraction for all scalar types, coverage of deprecated pointer extraction where supported, and ABI-compatibility tests for long-double aliases on relevant targets.
