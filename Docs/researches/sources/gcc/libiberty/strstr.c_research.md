# Research: sources/gcc/libiberty/strstr.c

## Purpose
Implements a simple portable `strstr` for systems lacking the libc substring-search routine.

## Important APIs/Data Structures
Sole API: `char *strstr (const char *s1, const char *s2)`. It depends on the local/host `strchr`, `strncmp`, and `strlen`.

## Control Flow
The function first computes `len = strlen(s2)` and returns `s1` immediately if the needle is empty. Otherwise it repeatedly calls `strchr` to find the next occurrence of the needle's first byte and then uses `strncmp` over `len` bytes to confirm or reject the full match.

## Dependencies
Includes `stddef.h` and references external `strchr`, `strncmp`, and `strlen`.

## Integration Points
This fallback composes other small string primitives in the same directory instead of duplicating more complicated search logic.

## Risks
Worst-case behavior is naive and quadratic on repetitive inputs. It assumes the helper primitives have standard semantics and does not optimize for long needles or large haystacks.

## Test/Build Signals
No in-file tests or build rules are present. The dependency on other fallback primitives is the main integration signal.
