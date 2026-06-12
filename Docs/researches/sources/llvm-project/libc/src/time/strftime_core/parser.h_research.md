# Research: sources/llvm-project/libc/src/time/strftime_core/parser.h

## Purpose
Implements the lightweight parser that splits an strftime format string into raw spans and parsed conversion sections.

## Important APIs/Data Structures
`Parser` owns `str` and `cur_pos`; `get_next_section()` returns `FormatSection`; private `parse_flags()` recognizes only `+` and `0`; width parsing uses `internal::strtointeger<int>`.

## Control Flow
`get_next_section()` returns a raw section until `%`, otherwise advances past `%`, parses flags, optional decimal width, optional `E`/`O` modifier, records the conversion byte, and returns the original raw span for fallback handling.

## Dependencies
Direct includes are `core_structs.h`, `hdr/types/struct_tm.h`, `src/__support/CPP/string_view.h`, `src/__support/ctype_utils.h`, `src/__support/macros/config.h`, `src/__support/str_to_integer.h`.

## Integration Points
Integrated by nearby libc entrypoints and build targets that include `sources/llvm-project/libc/src/time/strftime_core/parser.h`; callers rely on the declared namespace/API contract rather than a standalone executable.

## Risks
Only a subset of extension flags is parsed. A trailing `%` becomes a conversion with `conv_name` as NUL and relies on converter fallback behavior.

## Test/Build Signals
Build signals are successful compilation of targets including `sources/llvm-project/libc/src/time/strftime_core/parser.h` and focused libc tests that exercise the covered API paths and edge cases.
