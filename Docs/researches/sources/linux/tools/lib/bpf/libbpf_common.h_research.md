# Research: sources/linux/tools/lib/bpf/libbpf_common.h

## Purpose
`libbpf_common.h` provides small user-facing macros shared by public libbpf headers. Its main jobs are symbol visibility, deprecation annotation, version-gated deprecation, compatibility overloading helpers, and safe initialization/reset of option structs.

## Important APIs/Data Structures
- `LIBBPF_API` marks exported public symbols with default visibility unless a build overrides it.
- `LIBBPF_DEPRECATED` and `LIBBPF_DEPRECATED_SINCE` attach compiler deprecation attributes to APIs.
- `__LIBBPF_CURRENT_VERSION_GEQ` compares the configured `LIBBPF_MAJOR_VERSION` and `LIBBPF_MINOR_VERSION`.
- `___libbpf_cat`, `___libbpf_select`, `___libbpf_nth`, `___libbpf_cnt`, and `___libbpf_overload` implement argument-count-based macro overloading.
- `LIBBPF_OPTS(TYPE, NAME, ...)` declares and initializes an option struct with zeroed storage and `.sz = sizeof(struct TYPE)`.
- `LIBBPF_OPTS_RESET(NAME, ...)` clears an existing option struct and restores its size plus optional field values.

## Control Flow
This header is all macro expansion. Public headers include it, then declarations can annotate symbols with `LIBBPF_API` and option users can write stack-local initialized options with `LIBBPF_OPTS`. The option macros first zero the full object, then assign a compound literal that sets `.sz` and user-supplied fields. Reset uses a temporary object and copies it back into the caller's variable.

## Dependencies
It includes `<string.h>` for `memset` and `memcpy`, and `libbpf_version.h` for compile-time version macros. It relies on GNU C extensions such as statement expressions, `typeof`, variadic macros, and compound literals.

## Integration Points
`libbpf.h` and `libbpf_legacy.h` include this header for export annotations and option initialization. Implementation files use the initialized `.sz` field with internal validation macros from `libbpf_internal.h`. Version-gated deprecation markers depend on `LIBBPF_MAJOR_VERSION` and `LIBBPF_MINOR_VERSION`.

## Risks
The option initialization macros are compiler-extension-dependent and are not strictly portable C. The comment notes that compound literal padding zeroing is not guaranteed by the standard, although the explicit `memset` is intended to minimize padding garbage before assignment. Adding deprecation gates requires defining new `__LIBBPF_MARK_DEPRECATED_<major>_<minor>` helpers. Macro overloading is brittle if used with unexpected argument counts.

## Test/Build Signals
Useful build signals are successful compilation of public headers under supported GCC/Clang modes and ABI tests that initialize every public option struct with `LIBBPF_OPTS`. Deprecation behavior can be checked by compiling with warnings enabled at current version macros. Option compatibility tests should confirm `.sz` is set and reset correctly.
