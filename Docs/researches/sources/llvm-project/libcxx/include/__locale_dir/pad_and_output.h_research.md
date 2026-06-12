# Research: sources/llvm-project/libcxx/include/__locale_dir/pad_and_output.h

## Purpose

`pad_and_output.h` provides a shared formatting helper that writes a prepared character range with stream width padding inserted at a chosen point.

## Important APIs and Data Structures

- Generic `__pad_and_output(_OutputIterator, __ob, __op, __oe, ios_base&, __fl)` copies prefix, fill, and suffix.
- `ostreambuf_iterator` overload writes fill in a temporary `basic_string` and marks the iterator failed if `sputn` writes short.
- `__ob`, `__op`, and `__oe` define begin, padding insertion point, and end.

## Control Flow

The helper computes padding from `ios_base::width()` minus output length, copies `[__ob, __op)`, writes fill characters, copies `[__op, __oe)`, then resets width to zero. The streambuf overload first checks whether the iterator still owns a stream buffer.

## Dependencies

It depends on copy/fill algorithms, `ios_base`, `ostreambuf_iterator`, and `basic_string` through included facilities.

## Integration Points

`num_put` and `money_put` call this after constructing formatted buffers, using `__op` to implement left/right/internal alignment.

## Risks

Callers must pass a coherent pointer range and insertion point. The stream width reset is a required side effect; omitting it would break iostream formatting semantics. The streambuf overload must detect short writes.

## Test and Build Signals

Signals include numeric and monetary output alignment tests, internal padding tests, width reset tests, failing streambuf iterator tests, and no-localization builds excluding the helper.
