# Research: sources/gcc/libstdc++-v3/include/ext/codecvt_specializations.h

## Purpose
This header adds GNU extension locale support that routes character conversion through `iconv`. It defines an `encoding_state` object and a `std::codecvt` specialization parameterized on that state.

## Important APIs/Data Structures
- `__gnu_cxx::encoding_state`: stores internal/external encoding names, input/output `iconv_t` descriptors, BOM markers, and a byte-per-character ratio.
- `encoding_char_traits<_CharT>`: char traits variant using `encoding_state` as `state_type`.
- `std::codecvt<_InternT, _ExternT, encoding_state>`: partial specialization implementing the locale conversion facet.
- `__iconv_adaptor(...)`: wrapper normalizing `iconv`'s differing second-argument signatures across platforms.

## Control Flow
- `encoding_state` constructors optionally take internal encoding, external encoding, BOM values, and byte-width hints, then call `init()` to open paired `iconv` descriptors.
- Copy construction and assignment rebuild descriptors by copying the encoding metadata and reopening converters; descriptor runtime state is not preserved.
- `destroy()` closes descriptors if they were successfully opened.
- `codecvt::do_out()` converts internal to external bytes using `iconv`, optionally prefixing an internal BOM via a temporary stack buffer allocated with `__builtin_alloca`.
- `codecvt::do_in()` performs the reverse conversion, with symmetrical external-BOM handling.
- `do_unshift()` flushes shift state through `iconv`.
- `do_encoding()`, `do_always_noconv()`, `do_length()`, and `do_max_length()` expose standard facet metadata and conservative bounds.

## Dependencies
- `<locale>` and the `std::codecvt` facet framework.
- `<iconv.h>` and runtime `iconv_open`, `iconv`, `iconv_close`.
- libstdc++ runtime error helpers for descriptor-open failures.

## Integration Points
- `enc_filebuf.h` builds directly on `encoding_char_traits` and `encoding_state`.
- Locale-aware file and stream components can use this codecvt specialization to move between encoded file bytes and internal character sequences.
- The state object is designed to be shared conceptually across `char_traits`, `codecvt`, and `ctype`.

## Risks
- `encoding_state` copies encoding metadata but not dynamic conversion state, which can matter for stateful encodings.
- `iconv` behavior is platform-dependent; the adaptor addresses signature differences but not semantic differences across implementations.
- BOM injection uses stack allocation proportional to input size for a conversion call, which can be surprising for large buffers.
- Error reporting collapses many failure modes into `codecvt_base::error` or runtime exceptions during descriptor creation.

## Test/Build Signals
- Hosted-only extension; the file is omitted in non-hosted configurations.
- A strong build/runtime signal is whether `iconv` is available and linked for the target environment.
- Functional tests should cover `do_in`, `do_out`, `do_unshift`, BOM-prefixed conversions, and partial-buffer behavior.
