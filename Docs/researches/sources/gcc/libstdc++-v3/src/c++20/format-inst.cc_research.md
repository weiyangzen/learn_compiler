# Research: sources/gcc/libstdc++-v3/src/c++20/format-inst.cc

## Purpose
Forces explicit instantiation of the internal formatting engine entry point used by `<format>` for narrow and optional wide-character formatting contexts.

## Important APIs/Data Structures
- Instantiates `__format::__do_vformat_to<char, 1>(...)`.
- Optionally instantiates `__format::__do_vformat_to<wchar_t, 1>(...)` under `_GLIBCXX_USE_WCHAR_T`.
- Uses `_Sink_iter`, `format_context`, and `wformat_context`.

## Control Flow
No runtime logic exists. This is a pure template-instantiation unit that asks the compiler to emit selected internal formatter specializations into the library.

## Dependencies
- Includes `<format>`.
- Depends on the internal `std::__format` machinery declared by the header implementation.

## Integration Points
This file complements `format.cc`: `format.cc` provides supporting locale/encoding functionality, while `format-inst.cc` emits template code for the main formatting engine. The Makefiles compile it only when extern-template support is enabled.

## Risks
- Internal template signatures are not stable in the same way as public APIs, so implementation changes in `<format>` must be reflected here.
- Encoding-specific build flags matter because `Makefile.am` forces `-fexec-charset=UTF-8` for this file.

## Test/Build Signals
- `ENABLE_EXTERN_TEMPLATE` controls whether it is built.
- `Makefile.am` and `Makefile.in` give it custom compile rules with UTF-8 execution charset.
