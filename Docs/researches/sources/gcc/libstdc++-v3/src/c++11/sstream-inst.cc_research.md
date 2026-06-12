# Research: sources/gcc/libstdc++-v3/src/c++11/sstream-inst.cc

## Purpose
This file emits explicit instantiations for the string-stream classes. By default it targets the new SSO string ABI, but it can also be included under the old ABI by another file that predefines `_GLIBCXX_USE_CXX11_ABI`.

## Important APIs/Data Structures
The instantiated classes are `basic_stringbuf<char>`, `basic_istringstream<char>`, `basic_ostringstream<char>`, and `basic_stringstream<char>`, plus the `wchar_t` versions where supported. ABI selection is handled by a conditional definition of `_GLIBCXX_USE_CXX11_ABI`.

## Control Flow
There is no runtime logic. The file’s only branching is compile-time selection of the string ABI and optional wide-character support.

## Dependencies
It includes `<sstream>`, which brings in string-buffer and string-stream templates. Wide-character instantiation depends on `_GLIBCXX_USE_WCHAR_T`.

## Integration Points
These instantiations are the string-backed stream counterparts to the file and standard streams defined elsewhere. Because `basic_stringbuf` is string-ABI-sensitive, this unit matters directly for dual-ABI compatibility.

## Risks
String ABI mismatches are the primary risk because `sstream` templates embed `std::string` in their interface and storage. Missing wide-character coverage would show up as narrow link gaps for `wstringstream` users.

## Test/Build Signals
Useful validation includes round-tripping text through `stringstream`/`wstringstream` and confirming both default and legacy ABI builds resolve the correct symbols. Linkage is particularly important here because many members are template-heavy.
