# Research: sources/llvm-project/libcxx/src/regex.cpp

## Purpose
This file provides out-of-line regex support definitions: diagnostic text for `std::regex_error`, POSIX collation and character class lookup tables, and specialized execution for the regex "match any except newline" node for `char` and `wchar_t`.

## Important APIs/data structures
Publicly visible definitions include `regex_error::regex_error(regex_constants::error_type)` and `regex_error::~regex_error()`. Internal data structures include sorted `collationnames` arrays for ASCII or EBCDIC IBM-1047, `ClassNames` mapping POSIX class names to `ctype_base` masks or `__regex_word`, and comparator `use_strcmp`. Helper APIs are `__get_collation_name(const char*)` and `__get_classname(const char*, bool)`.

## Control flow
`make_error_type_string` maps standard and libc++ internal regex error codes to stable messages; the constructor stores the code after initializing `runtime_error`. Collation and class lookup use `std::lower_bound` over sorted static arrays, then verify exact `strcmp` equality. Case-insensitive class lookup expands upper/lower masks to alpha and expands word to alnum/upper/lower. The `__match_any_but_newline` specializations reject at end of input or on newline characters; otherwise they accept, consume one code unit, and advance to the first successor node. The wide specialization also rejects Unicode line and paragraph separators.

## Dependencies
The file depends on `<regex>`, `<algorithm>`, and `<iterator>`. It relies on regex engine internals declared in headers, locale/ctype masks, and platform character set macros for EBCDIC vs ASCII collation tables.

## Integration points
Regex parsing uses `__get_collation_name` and `__get_classname` for bracket expressions and POSIX classes. Regex matching uses the `__match_any_but_newline` node implementations for dot-like behavior. User code observes `regex_error` messages and codes when construction or matching fails.

## Risks
The lookup arrays must remain sorted according to `strcmp`; otherwise binary search silently fails. Character set conditionals are important for z/OS/EBCDIC correctness. Error strings are user-visible diagnostics. Newline handling differs for `char` and `wchar_t`; changing it can alter regex semantics.

## Test/build signals
Signals include regex construction failure tests for every error code, POSIX class and collation name tests, case-insensitive class tests, dot matching across CR/LF and wide Unicode separators, ASCII and EBCDIC builds, and ABI tests for `regex_error`.
