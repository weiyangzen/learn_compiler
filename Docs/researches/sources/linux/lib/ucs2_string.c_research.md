# Research: sources/linux/lib/ucs2_string.c

## Purpose
This file implements UCS-2 string length, copy, comparison, size, and UTF-8 conversion helpers.

## Important APIs/Data Structures
Exported APIs are `ucs2_strnlen()`, `ucs2_strlen()`, `ucs2_strsize()`, `ucs2_strscpy()`, `ucs2_strncmp()`, `ucs2_utf8size()`, and `ucs2_as_utf8()`. They operate on `ucs2_char_t` strings and byte buffers for UTF-8 output.

## Control Flow
Length helpers scan until NUL or a maximum character count. `ucs2_strscpy()` requires space for at least one NUL, copies up to `count` UCS-2 characters, returns the copied character count on finding NUL, or NUL-terminates and returns `-E2BIG` on truncation. `ucs2_strncmp()` compares character-by-character up to `len`. UTF-8 helpers first compute encoded byte size or encode each UCS-2 code unit into one, two, or three UTF-8 bytes, stopping before partial characters would exceed `maxlength`.

## Dependencies
The file depends on `linux/ucs2_string.h`, module exports, errno values, and fixed-width integer types.

## Integration Points
It is used by kernel subsystems that receive UCS-2/UTF-16-like firmware or platform strings and need safe copying or UTF-8 presentation.

## Risks
The code handles UCS-2 code units only; it does not combine surrogate pairs into Unicode scalar values. `ucs2_as_utf8()` uses `ucs2_strnlen(src, maxlength)`, so the byte limit also bounds the source character scan. Truncation must avoid emitting partial UTF-8 sequences.

## Test/Build Signals
Build success exports all UCS-2 helpers. Runtime signals include correct byte counts, NUL termination, `-E2BIG` truncation from `ucs2_strscpy()`, and valid UTF-8 byte boundaries.
