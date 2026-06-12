# Research: sources/llvm-project/libcxxabi/src/demangle/StringViewExtras.h

## Purpose
`StringViewExtras.h` provides tiny `std::string_view` helper functions for the demangler, currently limited to prefix checks. These helpers avoid relying on newer standard-library member functions and keep shared demangler code portable across libc++abi and LLVM copies.

## Important APIs/Data Structures
`starts_with(std::string_view self, char C)` returns true when the view is non-empty and its first character equals `C`.

`starts_with(std::string_view haystack, std::string_view needle)` returns true when `needle` is no larger than `haystack` and the leading slice of `haystack` equals `needle`. It performs the slice by removing the suffix after the needle length.

Both functions are `inline` and `noexcept` inside the demangle namespace.

## Control Flow
The character overload performs a simple empty check and first-character comparison. The string-view overload first rejects oversized needles, then shortens a copy of the haystack view and compares it with the needle.

## Dependencies
The file includes `DemangleConfig.h` for `DEMANGLE_NAMESPACE_BEGIN`/`DEMANGLE_NAMESPACE_END` and `<string_view>` for the view type.

## Integration Points
`ItaniumDemangle.h` uses `starts_with` when consuming parser input and when formatting special substitutions. Any shared demangler file that needs prefix checks can include this header without pulling in broader utilities.

The file is one of the canonical libc++abi demangle files copied to LLVM by `cp-to-llvm.sh`.

## Risks
The helpers assume the input views are valid. The string-view overload mutates only its local `haystack` copy, not the caller's view.

Future changes should preserve `inline` definitions and the small dependency footprint, because this header is included in low-level demangler code and mirrored into LLVM.

## Test/Build Signals
Build success verifies namespace macros and availability of `<string_view>`. Behavioral coverage is indirect through parser tests that depend on prefix matching, especially operator/special-substitution parsing and `consumeIf(std::string_view)`.
