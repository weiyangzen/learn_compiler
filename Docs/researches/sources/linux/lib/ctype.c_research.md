# Research: sources/linux/lib/ctype.c

## Purpose
This file provides the kernel character classification lookup table `_ctype`. It backs macros and helpers from `<linux/ctype.h>` for ASCII and extended byte classification.

## Important APIs/Data Structures
The only data structure is `const unsigned char _ctype[256]`, exported with `EXPORT_SYMBOL(_ctype)`. Each byte value maps to bit flags such as `_C`, `_S`, `_SP`, `_P`, `_D`, `_U`, `_L`, and `_X` describing control, whitespace, punctuation, digit, uppercase, lowercase, and hexadecimal classes.

## Control Flow
There is no runtime control flow. The file statically initializes all 256 entries and exposes the table for direct indexing by inline classification macros.

## Dependencies
It depends on `<linux/ctype.h>` for flag definitions, `<linux/compiler.h>`, and `<linux/export.h>`.

## Integration Points
Any kernel code using ctype helpers indirectly depends on this table. Exporting `_ctype` allows modules to use the same classification behavior as built-in code.

## Risks
Changing entries affects parsing behavior across the kernel. Values above 127 are classified with fixed historical semantics rather than locale-aware behavior, so callers must not expect user-space locale rules. Because consumers index by byte value, signed-char misuse by callers can still be a risk outside this file.

## Test/Build Signals
Build success mainly verifies flag names and export availability. Behavioral signals are unit or parser tests that exercise whitespace, digits, hex digits, alphabetic ranges, punctuation, and high-byte classifications.
