# Research: sources/linux/arch/alpha/include/asm/ftrace.h

## Purpose
This header is intentionally empty, acting as the Alpha architecture placeholder for ftrace-specific declarations.

## Important APIs/data structures
- Contains only the comment `/* empty */`.

## Control flow
None.

## Dependencies
- Inclusion sites expecting an architecture `asm/ftrace.h` path.

## Integration points
- Preserves include-path compatibility with generic tracing infrastructure even though Alpha provides no local additions here.

## Risks
- Placeholder status means any future Alpha ftrace customizations must be added carefully to avoid silently relying on absence.

## Test/build signals
- The relevant signal is simply successful compilation of tracing code that includes the header.
