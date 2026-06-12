# Research: sources/llvm-project/libcxx/include/__format/format_context.h

## Purpose
This header defines the formatting context object passed to formatter specializations. It binds an output iterator, an argument view, and optionally a locale, and it also provides a retargeted context used when formatting nested values into an internal buffer.

## Important APIs/Data Structures
- `format_context` aliases `basic_format_context<back_insert_iterator<__output_buffer<char>>, char>`.
- `wformat_context` is the wide-character equivalent when enabled.
- `__format_context_create` is a friend factory for constructing contexts with private constructors.
- `basic_format_context<OutIt, CharT>` exposes `arg`, `locale`, `out`, and `advance_to`.
- The `__retarget_buffer` specialization adapts arguments and locale access from an outer context while writing to a temporary buffer.

## Control Flow
Formatting functions create a context around the selected output iterator and argument view. Formatter specializations call `ctx.out()` to take the current iterator and `ctx.advance_to()` after writes, and call `ctx.arg(id)` for dynamic width/precision or nested formatter behavior. When an aggregate formatter needs to measure or pad nested output, the retarget specialization writes into a `__retarget_buffer` and converts requested arguments from the outer context on demand.

## Dependencies
This header depends on format buffers, argument storage, argument views, `format_error`, format forward declarations, output iterator concepts, `back_insert_iterator`, `addressof`, `move`, `monostate`, and optional locale support.

## Integration Points
`format_functions.h` constructs contexts for `vformat_to`, `format_to_n`, and `formatted_size`. Tuple/range-style formatters use the retargeted context to buffer nested output before applying outer width and alignment. All standard formatter specializations rely on the context interface.

## Risks
Contexts are move-only and expose output iterators by move, so formatter implementations must call `advance_to` correctly. Locale is lazily default-constructed, which can affect cost and behavior under `_LIBCPP_HAS_LOCALIZATION`. Retargeted handle arguments are not supported and throw `format_error`, which matters for nested user-defined formatters.

## Test/Build Signals
Tests should cover output iterator advancement, dynamic argument lookup, locale-aware formatting, retargeted tuple/range padding, no-locale builds, wide contexts, and diagnostics for unsupported retargeted handles.
