# Research: sources/gcc/libstdc++-v3/config/locale/generic/c_locale.h

## Purpose
Defines the generic, mostly classic-locale-only `__c_locale` abstraction and formatting helper for platforms without richer locale APIs.

## Important APIs/Data Structures
Defines `__c_locale` as `int*`, `_GLIBCXX_NUM_CATEGORIES` as `0`, and inline `__convert_from_v` which snapshots the current process locale string, switches to `"C"`, formats output, and restores the previous locale name if needed.

## Control Flow
`__convert_from_v` calls `setlocale(LC_ALL, 0)` to get the current name, copies it if it is not already `"C"`, switches the process locale to `"C"`, formats using `vsnprintf` or `vsprintf`, and then restores the previous locale name.

## Dependencies
Depends on `<clocale>` and compiler builtins for formatted varargs output.

## Integration Points
Used by the generic locale facets that only support the classic locale semantics. It is the minimal bridge that lets formatting code assume `"C"` rules temporarily.

## Risks
Because this backend manipulates the process-global locale, it is fundamentally weaker than the thread-local locale backends and unsuitable for true concurrent locale diversity. It is intentionally limited, and callers must not assume named-locale support.

## Test/Build Signals
Build signal: selected on platforms using the generic locale model. Test signal: successful classic-locale formatting tests and absence of named-locale expectations are the main indicators.
