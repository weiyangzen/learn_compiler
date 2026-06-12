# Research: sources/linux/arch/x86/lib/cmdline.c

## Purpose
Implements reusable x86 command-line parsers for boolean flags and `key=value` options, including fallback to the built-in kernel command line when configured.

## Important APIs/Data Structures
- Internal state machines `__cmdline_find_option_bool()` and `__cmdline_find_option()` scan bounded command-line buffers.
- Public APIs are `cmdline_find_option_bool()` and `cmdline_find_option()`.
- Uses small local enums to track parser states such as word start, compare, skip, and buffer-copy phases.

## Control Flow
- Both parsers iterate byte-by-byte up to `COMMAND_LINE_SIZE`, treating whitespace as token delimiters and avoiding dependence on NUL termination.
- Boolean parsing returns the 1-based position of the matched word; value parsing returns the last matched argument length and copies the argument into a caller buffer.
- Public wrappers first search the provided command line, then optionally retry against `builtin_cmdline` if `CONFIG_CMDLINE_BOOL` is enabled and the built-in line was not already merged.

## Dependencies
- Includes kernel string/ctype support plus `asm/setup.h`, `asm/cmdline.h`, and `asm/bug.h`.
- Relies on global boot-parameter state such as `builtin_cmdline` and `builtin_cmdline_added`.

## Integration Points
- Used by x86 boot and setup code that needs lightweight parsing without pulling in heavier generic argument machinery.
- The fallback behavior integrates platform/default command-line policy into the lookup API.

## Risks
- Parsing rules are intentionally simple; edge cases around repeated options or unusual spacing depend on these specific state machines.
- Return conventions differ between boolean and valued options, so caller misuse can be subtle.
- Bounded scanning avoids overruns but can silently truncate visibility if command lines exceed the configured size.

## Test/Build Signals
- Straight C code with no exports; exercised indirectly by x86 boot/setup paths.
- Build signals are mainly compile success against boot-parameter globals and macros.
