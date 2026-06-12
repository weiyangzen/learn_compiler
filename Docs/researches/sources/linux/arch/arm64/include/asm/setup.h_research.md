# Research: sources/linux/arch/arm64/include/asm/setup.h

## Purpose
This header carries a small set of arm64 boot/setup declarations, most notably boot arguments used by early assembly and the parser for the `rodata=` debug parameter.

## Important APIs/data structures
It exports `__fdt_pointer`, `boot_args[4]`, and the inline hook `arch_parse_debug_rodata(char *arg)`.

## Control flow
`arch_parse_debug_rodata()` is a simple string parser. It returns `false` for null or unknown input, sets `rodata_enabled` and `rodata_full` both true for `"on"`, both false for `"off"`, and only `rodata_enabled` for `"noalias"`. The macro alias at the end makes it visible as the generic arch hook.

## Dependencies
It depends on `linux/string.h` for `strcmp`, `uapi/asm/setup.h` for public setup definitions, and external globals `rodata_enabled` / `rodata_full` defined elsewhere in arm64 setup code.

## Integration points
Early boot code in `head.S` consumes `__fdt_pointer` and `boot_args`. The kernel command-line parser uses `arch_parse_debug_rodata()` to interpret arm64-specific rodata/debug MM behavior.

## Risks
The parser is tiny but directly controls page-protection policy during boot. The documented string values must stay consistent with boot-parameter documentation and setup code. The extern globals must exist or this header’s inline helper will compile but not link.

## Test/build signals
Validation comes from booting with `rodata=on/off/noalias` and observing the expected protection behavior. Link-time resolution of the extern symbols and correct early boot use of `__fdt_pointer` are additional signals.
