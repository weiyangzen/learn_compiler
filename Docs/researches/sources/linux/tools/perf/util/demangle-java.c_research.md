# Research: sources/linux/tools/perf/util/demangle-java.c

## Purpose
`demangle-java.c` converts OpenJDK-style Java method signatures from JVM descriptor notation into a readable form for perf symbol display.

## Important APIs/Data Structures
- Public API `java_demangle_sym(const char *str, int flags)` returns a newly allocated string or `NULL`.
- Parser modes distinguish prefix, class, function, type, and class-argument parsing.
- `base_types[]` maps JVM base type descriptors such as `I`, `J`, `D`, and `Z` to names.
- `JAVA_DEMANGLE_NORET` suppresses return-type output.

## Control Flow
`java_demangle_sym()` validates input, finds the final `)` that precedes the return type, allocates a buffer sized at three times the input, optionally demangles the return type first, adds a separating space, then demangles the class/function prefix through `__demangle_java_sym()`.

The internal parser walks descriptors one byte at a time. It rewrites slash-separated class names to dotted names, handles object descriptors between `L` and `;`, expands primitive types and arrays in type mode, preserves method parentheses, and rejects malformed mode transitions.

## Dependencies
- Uses perf `symbol.h` for flag definitions, Linux ctype and kernel `scnprintf`, and standard string/allocation headers.

## Integration Points
- Declared by `demangle-java.h` for symbol display paths.
- Shares the caller-frees-result convention with other perf demanglers.

## Risks
- Only OpenJDK descriptor syntax is handled; GCJ or nonstandard Java symbol encodings may return `NULL`.
- Buffer sizing is heuristic but intentionally generous; parser truncates at `maxlen - 1`.
- Malformed descriptors fail completely, so callers must retain original names.

## Test/Build Signals
- Test object, primitive, void, array, multi-argument, and no-return formatting.
- Test invalid descriptors and null input returning `NULL`.
