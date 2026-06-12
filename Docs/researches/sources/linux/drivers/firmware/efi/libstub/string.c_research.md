# Research: sources/linux/drivers/firmware/efi/libstub/string.c

## Purpose

This file supplies the subset of string and numeric parsing routines needed by the EFI stub without depending on the full kernel string library.

## Important APIs/Data Structures

- Implements `strlen`, `strnlen`, `strstr`, `strcmp`, `strncmp`, `simple_strtoull`, and `simple_strtol`.
- Optional FDT parameter support adds `strrchr` and `memchr` when not provided by architecture code.
- `simple_guess_base()` supports decimal, octal, and `0x` hexadecimal prefixes.
- Some functions are guarded by `EFI_HAVE_*` macros so architectures can provide optimized versions.

## Control Flow

The routines are straightforward byte-oriented loops. Numeric parsing guesses a base when zero is passed, skips a hex prefix for base 16, accumulates while digits are valid for the base, and returns the end pointer if requested. Signed parsing delegates to unsigned parsing after handling a leading minus sign.

## Dependencies

It depends on ctype helpers, kernel type definitions, and `memcmp()` from intrinsics or architecture support.

## Integration Points

Graphics option parsing, command-line parsing, SMBIOS string lookup, formatted printing, and FDT parameter code rely on this file. It forms part of the self-contained C environment used before the kernel proper is running.

## Risks

These helpers intentionally omit overflow detection and locale/Unicode handling. `strstr()` decrements `l1` before comparison inside the loop, so behavior must match the known kernel-derived implementation. Numeric parsing accepts only simple bases and can silently wrap large values.

## Test/Build Signals

Build signals are absence of missing libc/string symbols in EFI stub links. Runtime coverage comes from parsing `video=`, `efi=`, `mem_encrypt=`, initrd paths, SMBIOS strings, and FDT parameter strings.
