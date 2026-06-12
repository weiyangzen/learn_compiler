# Research: sources/gcc/libstdc++-v3/testsuite/std/format/debug.cc

## Purpose
Runs a broad C++23 regression suite for debug-formatting (`{:?}`), covering escaping, Unicode handling, malformed sequences, padding, precision, and formatter opt-in via `set_debug_format()`.

## Important APIs/Data Structures
Important APIs include `std::format`, the debug presentation `?`, the internal widening helper `std::__format::_Widen`, and a custom `std::formatter<DebugWrapper<T>, CharT>` that delegates to another formatter after calling `set_debug_format()` in `parse`.

## Control Flow
Overloaded `fdebug` helpers dispatch to `std::format`, then specialized test functions such as `test_basic_escapes`, `test_unicode_escapes`, `test_ill_formed_utf8_seq`, `test_fill`, `test_prec`, `test_padding`, and `test_formatters` each assert a distinct debug-formatting property; `main` runs the full sequence for both `char` and `wchar_t` flavors where applicable.

## Dependencies
The file depends on `<format>`, `testsuite_hooks.h`, endian-sensitive charset options, and a `4byte_wchar_t` effective target.

## Integration Points
This is one of the deepest `std::format` behavioral tests in the listed set, covering both built-in formatters and user formatter integration with debug mode.

## Risks
Results are charset- and width-sensitive, especially for Unicode and malformed-sequence cases; because it uses internal widening machinery, internal interface changes could also require test updates.

## Test/Build Signals
It is a `dg-do run { target c++23 }` case with explicit execution-charset options and a timeout factor increase; runtime success means every `VERIFY` and `static_assert` in the helper chain held.
