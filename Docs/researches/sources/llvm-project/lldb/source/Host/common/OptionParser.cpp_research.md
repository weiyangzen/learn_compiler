# Research: sources/llvm-project/lldb/source/Host/common/OptionParser.cpp

## Purpose
`OptionParser.cpp` wraps system or replacement getopt APIs behind LLDB's `OptionParser` interface. It serializes parser use, resets global getopt state, converts LLDB option definitions to `struct option`, and exposes parser result state.

## Important APIs and Data Structures
`OptionParser::Prepare` returns a `unique_lock` holding a static mutex and resets `optind`/`optreset`. Other APIs are `EnableError`, `Parse`, `GetOptionArgument`, `GetOptionIndex`, `GetOptionErrorCause`, and `GetShortOptionString`. `OptionParser::Option` references an `OptionDefinition`.

## Control Flow
Callers first call `Prepare` and keep the lock while parsing. `Parse` copies LLDB option definitions into a temporary null-terminated `std::vector<option>`, converts the optstring to a C string, and invokes `getopt_long_only` with `argc = argv.size() - 1`. Getter methods return global getopt state. `GetShortOptionString` walks a `struct option` array and builds a short-option string for alphabetic values without flags, adding colons for required or optional arguments.

## Dependencies
The file depends on `lldb/Host/OptionParser.h`, `lldb/Host/HostGetOpt.h`, `OptionDefinition`, and global getopt variables/functions.

## Integration Points
Command-line and command-option parsing code in LLDB uses this wrapper to avoid direct dependency on platform getopt quirks. `GetOptInc.cpp` may provide the actual implementation on some platforms.

## Risks
Getopt state is global, so the static mutex is required for thread safety. Callers must hold the lock returned by `Prepare`; the API relies on convention. `Parse` assumes `longopts` is terminated by an entry with `definition == nullptr`. The `argv.size() - 1` convention means the array is expected to include program name plus null terminator or equivalent LLDB-specific layout.

## Test/Build Signals
Tests should cover parser reset across calls, serialized parsing, long-only option handling, option arguments, error toggling, getter state, and short-option string construction. Build signals include glibc-specific reset through `optind = 0` vs `optreset`.
