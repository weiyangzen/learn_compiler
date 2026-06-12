# Research: sources/gcc/libquadmath/strtod/grouping.h

## Purpose
Declares helpers for validating locale-specific thousands-grouping in numeric strings and currently disables multibyte grouping validation with a macro fallback.

## Important APIs/data structures
- `const wchar_t *__correctly_grouped_prefixwc(...)`
- `const char *__correctly_grouped_prefixmb(...)`
- Macro override: `#define __correctly_grouped_prefixmb(b,e,t,g) e`

## Control flow
- This header itself has no executable control flow.
- It exposes the wide-character validator and forces the multibyte validator to accept the full candidate range by macro substitution, effectively disabling grouping enforcement for narrow-character input.

## Dependencies
- Wide-character type declarations supplied by including translation units.
- `attribute_hidden` visibility macro from the surrounding build.

## Integration points
- Included directly by [`sources/gcc/libquadmath/strtod/strtod_l.c`](../../../../../../sources/gcc/libquadmath/strtod/strtod_l.c) to validate grouping when `group` parsing is requested.
- Conceptually parallels output grouping support in `printf_fp.c`.

## Risks
- The multibyte fallback means narrow-character grouping is accepted without real validation, which may diverge from caller expectations.
- The header only declares the wide implementation; maintaining the actual implementation elsewhere is easy to miss when auditing behavior.

## Test/build signals
- Grouping-sensitive parsing tests should distinguish wide-character and narrow-character behavior.
- Build success mainly depends on the hidden-visibility attribute and wide-character declarations being available to consumers.
