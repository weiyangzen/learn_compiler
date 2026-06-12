# Research: sources/gcc/libstdc++-v3/src/c++11/string-io-inst.cc

## Purpose
This file emits the iostream extraction, insertion, and `getline` instantiations for the new SSO `std::string` ABI. It is the narrow-string I/O companion to `string-inst.cc`.

## Important APIs/Data Structures
The instantiated symbols are `operator>>(basic_istream<char>&, string&)`, `operator<<(basic_ostream<char>&, const string&)`, and the two `getline` overloads for `std::string`. The translation unit forces `_GLIBCXX_USE_CXX11_ABI 1` before including `<string>`, `<istream>`, and `<ostream>`.

## Control Flow
There is no runtime logic. The file simply materializes the template definitions for the new-ABI `string` type.

## Dependencies
It depends on the standard string and stream headers for the underlying operator and `getline` templates. Unlike the COW variants, it does not need a dual-ABI guard because this is the default ABI-facing instantiation path.

## Integration Points
These symbols are consumed by formatted text I/O involving `std::__cxx11::string`. They complement the old-ABI string I/O instantiation file so both ABIs can link stream code.

## Risks
The main risk is missing symbol coverage if stream/string declarations change and this file is not updated. Since it is mechanical, runtime behavior risk is low.

## Test/Build Signals
Linking and exercising extraction, insertion, and `getline` on `std::string` is the direct validation path. Dual-ABI builds should also confirm coexistence with the COW instantiation unit.
