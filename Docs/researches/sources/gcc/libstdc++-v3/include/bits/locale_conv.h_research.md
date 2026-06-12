# Research: sources/gcc/libstdc++-v3/include/bits/locale_conv.h

## Purpose
This header implements libstdc++ locale conversion helpers plus the deprecated C++11 conversion adapters `wstring_convert` and `wbuffer_convert`. It is responsible for driving `codecvt` facets over strings and stream buffers while preserving conversion state and reporting partial/error conditions.

## Important APIs/data structures
- `__do_str_codecvt` is the core conversion loop for string-based `codecvt` operations.
- `__str_codecvt_in`, `__str_codecvt_in_all`, `__str_codecvt_out`, and `__str_codecvt_out_all` adapt `codecvt::in` and `codecvt::out` for narrow/wide string conversion, with optional `char8_t` support.
- `__detail::_Scoped_ptr` is a tiny owning pointer wrapper used to manage dynamically allocated `codecvt` facets.
- `wstring_convert<_Codecvt, _Elem, ...>` owns a facet and converts between `byte_string` and `wide_string`, tracking conversion state and count.
- `wbuffer_convert<_Codecvt, _Elem, _Tr>` is a `basic_streambuf` adapter that converts a byte stream buffer into a wide-character buffer and back.

## Control flow
- `__do_str_codecvt` grows the output string in chunks based on `codecvt::max_length() + 1`, repeatedly invokes the chosen `in`/`out` member function, and stops on success, error, or when additional buffer growth is no longer necessary.
- On `codecvt_base::error`, `__do_str_codecvt` records how much input was consumed and returns `false`. On `noconv`, it assigns directly when internal and external character types match.
- `wstring_convert::from_bytes` and `to_bytes` reset `_M_state` unless persistent-state mode is enabled, call the relevant helper, then either return converted output, return configured error strings, or throw `range_error`.
- `wbuffer_convert::underflow` fills the get area by reading bytes from the wrapped `streambuf` and calling `_M_conv_get`; `_M_conv_get` preserves a putback area, handles partial leftover bytes via `_M_unconv`, and updates `setg`.
- `wbuffer_convert::overflow`, `xsputn`, and `sync` funnel pending wide output through `_M_conv_put`; `_M_conv_put` converts the put area to bytes, writes them to the wrapped byte buffer, and slides any remaining unconverted wide characters to the front.

## Dependencies
- Stream and string infrastructure: `<streambuf>`, `<bits/stringfwd.h>`, `<bits/allocator.h>`.
- Conversion facet support: `<bits/codecvt.h>`.
- Exception helpers are used indirectly through throwing routines such as `__throw_logic_error` and `__throw_range_error`.

## Integration points
- `codecvt` facets are the semantic engine for every conversion in this file, so behavior depends on the specific facet type supplied by the user or default-constructed by the adapters.
- `wstring_convert` offers a string-centric wrapper around facet conversion and is used by code that wants explicit stateful transcoding outside stream pipelines.
- `wbuffer_convert` integrates with existing byte-oriented `streambuf` objects, exposing them as wide-character stream buffers.
- Optional `char8_t` overloads extend the same helper model to UTF-8-like external character streams when the library is built with char8_t support.

## Risks
- Both adapters are deprecated, so future maintenance pressure may be low even though old code still depends on them.
- Conversion state handling is subtle: persistent `_M_state`, partial conversions, and `noconv` fast paths can diverge if the underlying facet has unusual behavior.
- `wbuffer_convert` manually manages fixed-size internal buffers plus leftover unconverted bytes, making partial-character boundary handling a likely bug surface.
- `wstring_convert` takes ownership of raw facet pointers; incorrect caller expectations about ownership would lead to double-delete bugs outside the wrapper.

## Test/build signals
- This header is largely inline/template code, so build success comes from locale/codecvt/string and stream adapter tests instantiating these templates.
- Important runtime coverage includes successful conversion, partial conversion, `error` and `noconv` paths, state persistence across repeated calls, `converted()` counts, and stream-buffer underflow/overflow behavior.
- Char8_t-specific overloads need separate build/test coverage because they are gated by `_GLIBCXX_USE_CHAR8_T`.
