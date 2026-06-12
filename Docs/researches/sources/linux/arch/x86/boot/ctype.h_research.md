# Research: sources/linux/arch/x86/boot/ctype.h

## Purpose
Provides the tiny character-class helpers the setup code needs without depending on the full kernel ctype implementation.

## Important APIs/Data Structures
- Inline `isdigit` recognizes decimal digits.
- Inline `isxdigit` accepts decimal digits plus lowercase and uppercase hexadecimal letters.

## Control Flow
There is no standalone control flow; callers inline these predicates into string parsing and formatting routines. `isxdigit` builds on `isdigit` before checking alphabetic hex ranges.

## Dependencies
No external dependencies beyond the basic C boolean constants visible through surrounding includes.

## Integration Points
Used by setup-local string parsers in files such as `printf.c`, `string.c`, and early console option parsing.

## Risks
The helpers are intentionally incomplete compared with full libc/kernel ctype support, so code must not assume locale or broader character classification behavior.

## Test/Build Signals
Build signal is trivial inlining everywhere it is included. Runtime signal is correct parsing of numeric command-line and format-string fragments.
