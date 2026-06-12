# Research: sources/gcc/libstdc++-v3/include/bits/regex_error.h

## Purpose
This header defines regex-specific error categories and the `std::regex_error` exception type used by the regex parser, compiler, and execution layers.

## Important APIs and Data Structures
- `std::regex_constants::error_type` enumerates failure classes such as `error_collate`, `error_escape`, `error_backref`, `error_brack`, `error_paren`, `error_badbrace`, `error_range`, `error_space`, `error_badrepeat`, `error_complexity`, and `error_stack`.
- `std::regex_error` derives from `std::runtime_error` and stores an `error_type` code in `_M_code`.
- Public API surface is small: constructor, destructor, and `code()`.
- Internal helpers `__throw_regex_error(error_type)` and `__throw_regex_error(error_type, const char*)` centralize exception throwing.

## Control Flow
- Regex subsystems detect specific parse/compile/execute failures and call the throw helpers declared here.
- The throwing helper constructs `regex_error` with both a machine-readable code and a human-readable message.
- Callers can catch `regex_error` and branch on `code()` to distinguish grammar, resource, or complexity failures.

## Dependencies
- Depends on `std::runtime_error` and surrounding regex constant declarations.
- Used by scanner, compiler, automaton, and executor code, even though most of those definitions live in separate headers and `.tcc` files.

## Integration Points
- `_Compiler` and `_Scanner` use these errors for invalid tokens, classes, escapes, ranges, and grammar conflicts.
- `_NFA` construction uses `error_space` when the state limit is exceeded.
- Executor logic can raise `error_complexity` or `error_stack` style failures through the same mechanism.
- Public `<regex>` APIs surface these exceptions directly to callers.

## Risks
- The enum comment notes that `_S_error_collate` ended up as zero, which is a historical oddity worth preserving in compatibility-sensitive code.
- Error reporting quality depends on callers selecting the right code and message; the type itself is intentionally thin.
- Because the helper is inline and `[[noreturn]]`, mismatches between declaration and use would become pervasive across the regex subsystem.

## Test and Build Signals
- This header is mostly ABI surface: enum values and exception behavior are what matter.
- Tests should cover both exception type and `code()` value, not just message text.
- The presence of internal throw helpers suggests most behavioral coverage is indirect through parser/compiler/executor tests.
