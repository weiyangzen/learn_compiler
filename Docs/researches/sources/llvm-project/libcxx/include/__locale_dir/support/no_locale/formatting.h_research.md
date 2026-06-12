# Research: sources/llvm-project/libcxx/include/__locale_dir/support/no_locale/formatting.h

## Purpose

`support/no_locale/formatting.h` provides C-style formatted output wrappers for platforms that do not apply per-locale formatting.

## Important APIs and Data Structures

- Variadic template `__snprintf(char*, size_t, __locale_t, const char*, _Args&&...)` calls `std::snprintf`.
- Variadic template `__asprintf(char**, __locale_t, const char*, _Args&&...)` calls `::asprintf`.
- Format attributes are preserved for Clang-based compilers and disabled for others where unsupported.

## Control Flow

Both wrappers forward arguments with `std::forward`, discard the locale object, and return the underlying formatting result. Diagnostic pragmas suppress warnings around nonliteral variadic formatting.

## Dependencies

The header depends on `__config`, `std::forward`, and `<cstdio>`.

## Integration Points

LLVM libc support includes this file so numeric and monetary formatting code can call the normalized `std::__locale::__snprintf` and `__asprintf` APIs.

## Risks

Ignoring locale means decimal formatting follows the global/default C behavior. `asprintf` is non-standard and may require platform support. Incorrect format-attribute handling could reduce compiler diagnostics.

## Test and Build Signals

Signals include no-locale formatting builds, `snprintf`/`asprintf` smoke tests, allocation-failure handling in callers, and compiler warning checks for format attributes.
