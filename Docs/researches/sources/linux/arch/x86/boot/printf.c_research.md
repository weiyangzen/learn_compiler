# Research: sources/linux/arch/x86/boot/printf.c

## Purpose
Provides a compact setup-time `printf` implementation for diagnostics. It supports a useful subset of integer, pointer, character, and string formatting without pulling in the full kernel formatting machinery.

## Important APIs/Data Structures
- `skip_atoi` parses numeric field widths from a format string.
- `number` renders an integer according to padding, sign, width, and radix flags.
- `vsprintf` is the core formatter implementing `%c`, `%s`, `%p`, `%n`, `%o`, `%x`, `%X`, `%d`, `%i`, and `%u`.
- `sprintf` and `printf` wrap `vsprintf`, with `printf` sending the result through setup-time `puts`.

## Control Flow
Callers either format into a caller-provided buffer through `sprintf` or directly to the console through `printf`. `vsprintf` walks the format string, parses flags, width, precision, and qualifier, then dispatches to `number` or specialized handlers for strings, characters, pointers, and literal `%` characters.

## Dependencies
Depends on local `ctype.h`, basic string helpers, and the setup console output routines exposed by `boot.h`.

## Integration Points
Used across setup code for CPU failure reports, menu output, and general debug printing. It is intentionally feature-limited but sufficient for boot diagnostics.

## Risks
The file explicitly omits 64-bit format support, so callers must not assume full libc/kernel formatting behavior. Since output funnels to the primitive setup console, long formatted messages are still only as reliable as the firmware text path underneath.

## Test/Build Signals
Build signal is successful setup-object linkage with no dependency on the full kernel `vsnprintf` stack. Runtime signal is readable formatted diagnostics during setup and menu handling.
