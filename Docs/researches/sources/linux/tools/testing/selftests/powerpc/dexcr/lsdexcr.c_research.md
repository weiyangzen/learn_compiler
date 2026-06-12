# Research: sources/linux/tools/testing/selftests/powerpc/dexcr/lsdexcr.c

## Purpose
Command-line helper that prints current DEXCR, HDEXCR, effective bits, and per-aspect configuration/support state.

## Important APIs/Data Structures
Uses global `dexcr`, `hdexcr`, `effective`, printing helpers `print_list`, `print_dexcr`, `print_aspect`, `print_aspect_config`, and the `aspects[]` table.

## Control Flow
`main` reads DEXCR sources, iterates aspect metadata, and prints raw masks plus user-facing names, descriptions, support, editability, and current status.

## Dependencies
Depends on `dexcr.h`, `utils.h`, `reg.h`-backed SPR reads, and DEXCR prctl support.

## Integration Points
Built as a helper for observing state while developing or debugging DEXCR tests.

## Risks
Output is diagnostic rather than KTAP. Unsupported hardware or prctl constants can make aspect lines misleading if not handled explicitly.

## Test/Build Signals
Build success creates `lsdexcr`; runtime success is readable DEXCR state printed to stdout with zero exit.
