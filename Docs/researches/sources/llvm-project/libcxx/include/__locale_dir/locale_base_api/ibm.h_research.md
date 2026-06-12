# Research: sources/llvm-project/libcxx/include/__locale_dir/locale_base_api/ibm.h

## Purpose

`ibm.h` provides compatibility pieces for IBM-oriented locale support, especially z/OS, where some POSIX locale APIs need fallbacks.

## Important APIs and Data Structures

- `__setAndRestore` temporarily switches locales and creates a C locale when passed a null locale.
- Inline `strtod_l`, `strtof_l`, and `strtold_l` call global conversion functions under `__setAndRestore`.
- A local `vasprintf` implementation allocates and resizes a buffer around `vsnprintf`.

## Control Flow

`__setAndRestore` installs either the supplied locale or a newly created C locale in its constructor and restores/frees in its destructor. The `strto*_l` wrappers rely on this RAII switch. `vasprintf` first tries a 256-byte buffer, then reallocates if the formatted size is larger.

## Dependencies

The header depends on IBM support headers under `__support/ibm` and `__support/xlocale` when `__MVS__` is defined, plus C locale, stdarg, stdio, and cstdlib facilities.

## Integration Points

It is included by the generic compatibility branch of `locale_base_api.h` before BSD fallback wrappers, making missing `strto*_l` and `vasprintf` names available to later wrappers.

## Risks

Locale switching is a compatibility workaround and can be sensitive to thread-local locale behavior. The `vasprintf` implementation must handle `va_copy`, allocation failures, and `realloc` failure correctly.

## Test and Build Signals

Signals include z/OS/IBM target builds, localized numeric parsing through `strto*_l`, formatting allocation tests, and C++03 builds where `va_copy` may require the builtin fallback.
