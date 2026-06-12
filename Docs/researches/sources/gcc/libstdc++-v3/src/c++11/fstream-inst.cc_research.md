# Research: sources/gcc/libstdc++-v3/src/c++11/fstream-inst.cc

## Purpose
This file emits explicit instantiations for the standard file-stream classes under the new string ABI build. It ensures common `fstream` templates are materialized in the library rather than at user compile sites.

## Important APIs/Data Structures
The instantiated classes are `basic_filebuf<char>`, `basic_ifstream<char>`, `basic_ofstream<char>`, and `basic_fstream<char>`, plus the equivalent `wchar_t` classes when enabled. `_GLIBCXX_USE_CXX11_ABI` is set to `1` before including `<fstream>`.

## Control Flow
There is no runtime control flow. Compilation simply emits the concrete template class definitions.

## Dependencies
The file includes `<fstream>` and relies on the standard library headers for all implementation details. Wide-character instantiation is conditional on `_GLIBCXX_USE_WCHAR_T`.

## Integration Points
These instantiations supply the exported stream/file classes used by user code doing file I/O with the C++11 string ABI. They also interact indirectly with locale, streambuf, and exception support emitted in nearby files.

## Risks
The main risk is missing symbol coverage if expected stream templates are not instantiated, especially for wide-character builds. Since the unit is mechanical, behavioral defects would usually come from the headers rather than this file itself.

## Test/Build Signals
Successful linkage of `ifstream`, `ofstream`, and `fstream` code is the primary signal. Additional confidence comes from wide-character file stream tests on configurations that enable `wchar_t`.
