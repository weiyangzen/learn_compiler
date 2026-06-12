# Research: sources/gcc/libstdc++-v3/config/locale/generic/codecvt_members.cc

## Purpose
Implements the generic `codecvt<wchar_t, char, mbstate_t>` facet using the process-global multibyte conversion functions rather than locale-object-specific variants.

## Important APIs/Data Structures
Defines `do_out`, `do_in`, `do_unshift`, `do_encoding`, `do_always_noconv`, `do_length`, and `do_max_length` for the wide-char codecvt specialization.

## Control Flow
`do_out` converts each wide char with `wcrtomb`, sometimes through a temporary `MB_LEN_MAX` buffer when destination capacity is uncertain. `do_in` loops with `mbrtowc`, preserving a temporary state so partial sequences do not corrupt the caller's state. The other functions inspect or advance conversion state to report encoding characteristics and length without violating the codecvt contract.

## Dependencies
Depends on `<locale>`, `<cstdlib>`, `<climits>`, `<cstring>`, and the C multibyte conversion API.

## Integration Points
Used by the generic locale backend for wide/narrow stream transcoding when no per-locale object API exists.

## Risks
Like the rest of the generic locale backend, this implementation inherits process-global locale behavior. Stateful encodings make partial/error handling important, and misuse of `mbstate_t` or buffer sizing would break wide-stream correctness.

## Test/Build Signals
Build signal: generic locale codecvt backend. Test signal: wide stream and codecvt conformance tests with partial multibyte sequences and invalid inputs are the practical validators.
