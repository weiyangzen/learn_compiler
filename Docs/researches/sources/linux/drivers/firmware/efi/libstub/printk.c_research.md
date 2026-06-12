# Research: sources/linux/drivers/firmware/efi/libstub/printk.c

## Purpose

This file implements EFI-stub console output and log-level filtering. It converts UTF-8 kernel-style messages into UCS-2/UTF-16 output for UEFI text consoles and provides `efi_printk()` used by stub logging macros.

## Important APIs/Data Structures

- `efi_loglevel` defaults to `LOGLEVEL_NOTICE` and is adjusted by `quiet` or `efi=debug`.
- `efi_char16_puts()` writes UCS-2 strings through `ConOut->OutputString`.
- `utf8_to_utf32()` decodes UTF-8 with replacement for invalid sequences.
- `efi_puts()` converts UTF-8 to UTF-16 chunks and normalizes newlines for firmware consoles.
- `efi_printk()` parses kernel log-level prefixes, filters by `efi_loglevel`, formats with `vsnprintf()`, and prints.

## Control Flow

Messages are formatted into a fixed local buffer, optionally prefixed by kernel log-level markers. If the message level is visible, `efi_puts()` walks the UTF-8 text, emits UTF-16 code units, handles surrogate pairs when needed, and flushes chunks to firmware output.

## Dependencies

It depends on EFI simple text output protocol, local `vsnprintf()`, ctype/string helpers, kernel log-level constants, and the initialized `efi_system_table`.

## Integration Points

Every `efi_info`, `efi_warn`, `efi_err`, and `efi_debug` macro in `efistub.h` routes here. It is the main diagnostic path before normal kernel logging exists, including zboot, x86 decompressor, and FDT handoff failures.

## Risks

Firmware console output can be missing or fragile, so diagnostics must tolerate absent `ConOut`. The fixed buffer truncates long messages. UTF-8 decoding is intentionally compact and may replace malformed input. Excess logging before ExitBootServices can change timing on buggy firmware.

## Test/Build Signals

Build signals include successful linking of stub logging macros. Runtime signals are visible early EFI messages, correct quiet/debug filtering, and readable Unicode conversion for `%ls` paths and firmware strings.
