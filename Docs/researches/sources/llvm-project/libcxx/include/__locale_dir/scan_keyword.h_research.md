# Research: sources/llvm-project/libcxx/include/__locale_dir/scan_keyword.h

## Purpose

`scan_keyword.h` implements `__scan_keyword`, a locale-aware helper for matching an input stream against a range of keyword strings.

## Important APIs and Data Structures

- `__scan_keyword(_InputIterator&, _InputIterator, _ForwardIterator, _ForwardIterator, const _Ctype&, ios_base::iostate&, bool)` returns the matching keyword iterator or `__ke`.
- Per-keyword status values track does-not-match, might-match, and does-match.
- A 100-byte stack status buffer is used first; larger keyword sets allocate with `malloc` managed by `unique_ptr`.

## Control Flow

The algorithm initializes each keyword as possible or already matched if empty. It peeks input characters, optionally folds case through the ctype facet, updates each keyword's status at the current index, consumes the input only when at least one keyword matched that character, and prefers the first fully matched keyword. EOF and fail states are reflected in `__err`.

## Dependencies

It depends on iterator traits, `unique_ptr`, `ios_base::iostate`, ctype-like case conversion, and allocation helpers.

## Integration Points

`num_get` uses it for `boolalpha` names, and `time_get` uses it for weekday, month, and AM/PM names.

## Risks

Prefix keywords require careful longest-match behavior; consuming input for a failed longer keyword can intentionally reject a shorter prefix. Allocation failures throw. Case-insensitive behavior depends on the provided ctype facet.

## Test and Build Signals

Signals include boolalpha parsing, month/weekday parsing, prefix ambiguity tests, empty keyword tests, EOF/failbit tests, and large keyword sets that exceed the stack status buffer.
