# Research: sources/llvm-project/libcxx/src/ios.instantiations.cpp

## Purpose

`ios.instantiations.cpp` provides explicit template instantiations for libc++ standard stream templates. These instantiations centralize emitted code and exported ABI for common `char`, optional `wchar_t`, string stream, and filesystem stream specializations.

## Important APIs and Data Structures

- Original explicit instantiations include `basic_ios<char>`, `basic_streambuf<char>`, `basic_istream<char>`, `basic_ostream<char>`, and `basic_iostream<char>`.
- Wide-character instantiations are enabled by `_LIBCPP_HAS_WIDE_CHARACTERS`.
- Additional instantiations include `basic_stringbuf<char>`, `basic_stringstream<char>`, `basic_ostringstream<char>`, and `basic_istringstream<char>`.
- Filesystem-gated instantiations include `basic_ifstream<char>`, `basic_ofstream<char>`, and `basic_filebuf<char>`.

## Control Flow

There is no runtime control flow. The translation unit includes the relevant standard headers, enters namespace `std`, and asks the compiler to instantiate selected templates with `_LIBCPP_CLASS_TEMPLATE_INSTANTIATION_VIS` visibility.

## Dependencies

The file includes `<__config>`, `<fstream>`, `<ios>`, `<istream>`, `<ostream>`, `<sstream>`, and `<streambuf>`. Conditional sections depend on `_LIBCPP_HAS_WIDE_CHARACTERS` and `_LIBCPP_HAS_FILESYSTEM`.

## Integration Points

These instantiations integrate the headers' template definitions with the libc++ shared library ABI. User code including iostream headers can rely on library-provided definitions for common stream specializations instead of instantiating all code locally.

## Risks

Adding, removing, or changing visibility of explicit instantiations can affect ABI, binary size, and link behavior. Availability of later-added instantiations is tied to `_LIBCPP_AVAILABILITY_HAS_ADDITIONAL_IOSTREAM_EXPLICIT_INSTANTIATIONS_1`, so platform deployment policy matters. Conditional gates must match headers and build configuration.

## Test and Build Signals

Build signals include successful libc++ library builds and ABI list checks for exported stream symbols. Runtime and link signals include programs using char streams, optional wide streams, string streams, and file streams without missing symbols or duplicate-definition problems.
