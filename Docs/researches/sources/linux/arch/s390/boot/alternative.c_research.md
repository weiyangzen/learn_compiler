# Research: sources/linux/arch/s390/boot/alternative.c

## Purpose
This file adapts the generic s390 alternative-instruction machinery for the boot environment and adds boot-time parsing for the `debug-alternative` command-line parameter.

## Important APIs/Data Structures
It includes the main implementation via `../kernel/alternative.c` after redefining `boot_fmt` and `a_debug` for boot logging. Its local APIs are `alt_debug_all()`, `alt_debug_modify()`, `alt_debug_parse()`, and `alt_debug_setup()`. The global state it manipulates is `alt_debug`.

## Control Flow
`alt_debug_setup()` parses an optional command-line string describing which alternative categories to trace. Without an argument it enables all facility, feature, and speculative debug categories. With an argument it parses semicolon-separated type selectors and optional ranges, using `alt_debug_parse()` to handle syntax like `type:range`, `type:!range`, or plain `type`. The parser ultimately sets or clears facility/feature bits in `alt_debug` through `alt_debug_modify()`.

## Dependencies
It depends on the shared s390 alternative patching implementation in `../kernel/alternative.c`, early boot logging from `boot.h`, and helper bit operations such as `__set_facility()` and `__set_machine_feature()`.

## Integration Points
This file is the boot-environment wrapper around the normal alternative patching engine, allowing early boot code to use the same alternative mechanism while directing diagnostics to boot logging and supporting command-line debugging controls.

## Risks
The parser is permissive and debug-oriented, so malformed strings mostly stop parsing rather than hard-failing. The real risk is conceptual: boot alternative patching is extremely low level, and overly broad debug output or incorrect debug filters can complicate already fragile early-boot investigation.

## Test/Build Signals
The main signal is boot-time debug output in response to `debug-alternative` parameters. Successful inclusion of `../kernel/alternative.c` in the boot environment is the key build integration point.
