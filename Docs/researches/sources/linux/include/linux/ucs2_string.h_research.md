# Research: sources/linux/include/linux/ucs2_string.h

## Purpose
This header declares helpers for working with UCS-2 encoded strings in kernel code.

## Important APIs/data structures
- `ucs2_char_t` is a `u16` UCS-2 code unit.
- APIs include `ucs2_strnlen()`, `ucs2_strlen()`, `ucs2_strsize()`, `ucs2_strscpy()`, `ucs2_strncmp()`, and `ucs2_utf8size()`.

## Control flow
Callers measure UCS-2 strings with bounded or unbounded helpers, compute byte size, copy strings with truncation-aware semantics, compare strings, or compute the UTF-8 space needed for conversion.

## Dependencies
The header includes type definitions for `size_t` and `NULL`.

## Integration points
It integrates firmware, EFI, filesystem, and device code that receives UCS-2 strings and needs safe length, comparison, or conversion sizing helpers.

## Risks
UCS-2 is fixed-width and does not fully model all Unicode scalar values. Callers must pass proper maximum lengths for firmware-provided buffers to avoid overreads. Copy count units are UCS-2 characters, not bytes.

## Test/build signals
Signals include bounded length tests, truncating copy behavior, comparison results, UTF-8 size calculation, and handling of unterminated firmware strings.
