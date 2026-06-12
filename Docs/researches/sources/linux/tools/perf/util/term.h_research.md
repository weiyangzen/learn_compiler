# Research: sources/linux/tools/perf/util/term.h

## Purpose
Declares the terminal utility interface without forcing all consumers to include termios/ioctl details.

## Important APIs/Data Structures
- Primary symbols visible in this file: termios, winsize, get_term_dimensions(), set_term_quiet_input().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
Consumers provide storage for winsize or termios state and call the implementation in term.c.

## Dependencies
- Direct includes observed in the file: No direct include dependencies beyond declarations in this file..
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
This header is the narrow dependency boundary for perf UI code that only needs terminal dimensions or input mode changes.

## Risks
Forward declarations keep compile dependencies light, but callers still need platform headers when they dereference the opaque structures.

## Test/Build Signals
- Compile consumers with and without direct termios includes to confirm the forward declaration boundary remains valid.
- Review build matrix coverage because this file contains preprocessor-gated paths.
