# Research: sources/linux/drivers/firmware/efi/libstub/skip_spaces.c

## Purpose

This small helper provides the kernel-style `skip_spaces()` routine inside the EFI stub string environment.

## Important APIs/Data Structures

- `skip_spaces(const char *str)` advances past leading ASCII whitespace using `isspace()`.
- It returns a mutable `char *` for compatibility with kernel helper conventions.

## Control Flow

The function loops while the current byte is classified as whitespace, then returns the first non-space position.

## Dependencies

It depends on `<linux/ctype.h>` and simple string/types headers.

## Integration Points

`efi_parse_options()` uses it before tokenizing the copied command line. Any other stub parser can reuse it without linking the full kernel string library.

## Risks

It only understands byte-oriented whitespace and does not validate encoding. Returning non-const from const input follows kernel convention but can hide accidental mutation by callers.

## Test/Build Signals

Build signal is successful linking of option parsing. Runtime behavior is covered by command lines with leading spaces, tabs, or no whitespace.
