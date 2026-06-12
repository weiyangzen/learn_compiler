# Research: sources/llvm-project/libcxx/include/__format/format_parse_context.h

## Purpose
This header defines the parse context passed to formatter `parse` member functions. It tracks the unconsumed format-spec range and enforces automatic versus manual argument indexing rules.

## Important APIs/Data Structures
- `basic_format_parse_context<CharT>` stores begin/end iterators, indexing mode, next automatic id, and the argument count.
- Public methods are `begin`, `end`, `advance_to`, `next_arg_id`, and `check_arg_id`.
- `format_parse_context` and `wformat_parse_context` are standard aliases.
- The private `_Indexing` enum records unknown, manual, or automatic indexing mode.

## Control Flow
Construction initializes the iterator range and argument count. `next_arg_id` rejects use after manual indexing, switches unknown mode to automatic, performs constexpr bounds rejection, and returns/increments the next id. `check_arg_id` rejects use after automatic indexing, switches unknown mode to manual, and performs constexpr bounds rejection for explicit ids. `advance_to` moves the parse cursor after a formatter consumes input.

## Dependencies
The header depends on `format_error`, `is_constant_evaluated`, `string_view`, and libc++ config. Wide-character aliases depend on `_LIBCPP_HAS_WIDE_CHARACTERS`.

## Integration Points
`format_string.h` uses this context when parsing argument ids. `format_functions.h` creates it for whole-format-string parsing and passes it to each formatter's `parse`. User-defined formatter specializations receive this type through the standard API.

## Risks
Automatic/manual mode errors are observable and must match the standard. Bounds checks are only forced during constant evaluation, so runtime out-of-range handling happens later through empty arguments. Formatter implementations must call `advance_to` consistently or the replacement-field parser will see stale input.

## Test/Build Signals
Tests should cover mixing automatic and manual indexing in both directions, constexpr out-of-range ids, formatter parse cursor advancement, empty format specs, and wide parse contexts.
