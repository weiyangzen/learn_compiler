# Research: sources/llvm-project/libcxx/include/__format/concepts.h

## Purpose

`concepts.h` defines libc++ internal and public formatting concepts used to constrain formatter implementations and detect whether a type is formattable for a character type.

## Important APIs and Data Structures

- `__fmt_char_type<_CharT>` accepts `char` and, when wide characters are enabled, `wchar_t`.
- `__fmt_iter_for<_CharT>` is a minimal output iterator alias, implemented as `_CharT*`.
- `__formattable_with<_Tp, _Context, _Formatter>` checks formatter semiregularity, parse return type, and format return type.
- `__formattable<_Tp, _CharT>` specializes the check for `basic_format_context<__fmt_iter_for<_CharT>, _CharT>`.
- In C++23 and later, public `formattable<_Tp, _CharT>` aliases the internal formattable concept.

## Control Flow

There is no runtime control flow. Compile-time requires-expressions instantiate the selected formatter type, validate `parse` against a `basic_format_parse_context`, and validate `format` against a basic format context using the minimal iterator.

## Dependencies

The header depends on concepts such as `same_as` and `semiregular`, `basic_format_parse_context`, forward declarations for `formatter` and `basic_format_context`, and type traits for removing references and const qualifiers.

## Integration Points

Formatter specializations, range formatting, container adaptor formatting, and buffer code use these concepts to constrain overloads to supported character and value types. The C++23 `formattable` concept is user-visible through standard formatting headers.

## Risks

Concept definitions must match standard wording closely. Overly strict checks can reject valid formatters, while overly loose checks can admit types that fail later in formatting. The minimal iterator must be enough to test formatters without depending on heavyweight concrete format contexts.

## Test/Build Signals

Signals include concept satisfaction for built-in formatter-supported types, rejection of non-semiregular or malformed formatters, correct behavior for `const` and reference-qualified input types, conditional wide-character support, and public `formattable` availability only in C++23 and later.
