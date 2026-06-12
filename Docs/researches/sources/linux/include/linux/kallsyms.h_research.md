# Research: sources/linux/include/linux/kallsyms.h

## Purpose
`kallsyms.h` exposes kernel symbol lookup, formatting, and address classification helpers. It supports diagnostics, tracing, debugging, module loading, and controlled symbol-value visibility.

## Important APIs and Data Structures
Important constants are `KSYM_NAME_LEN` and `KSYM_SYMBOL_LEN`. Helpers include `is_kernel_text()`, `is_kernel()`, `is_ksym_addr()`, `dereference_symbol_descriptor()`, and `print_ip_sym()`. With `CONFIG_KALLSYMS`, exported APIs include `kallsyms_lookup_name()`, `kallsyms_lookup()`, `kallsyms_lookup_size_offset()`, symbol iteration callbacks, `sprint_symbol*()`, `sprint_backtrace*()`, and `lookup_symbol_name()`.

## Control Flow
Address classification checks core kernel ranges, init text, and gate areas. Function-descriptor architectures dereference kernel or module function descriptors before returning printable/function addresses. If `CONFIG_KALLSYMS` is disabled, lookup functions return empty strings, `NULL`, zero, or negative operation-not-supported style errors.

## Dependencies
The header depends on errno, build-id sizing, kernel helpers, memory/module definitions, and `asm/sections.h`. Function-descriptor handling depends on module lookup under RCU.

## Integration Points
Stack traces, `%pS` formatting, kprobes-like tooling, module diagnostics, live debugging, and KDB/KGDB can consume kallsyms. `kallsyms_show_value()` gates exposure of raw symbol values based on credentials and kernel policy.

## Risks
Symbol address exposure has security implications, so visibility decisions must honor `kallsyms_show_value()`. Function descriptor dereferencing is architecture-specific. Consumers must handle disabled kallsyms gracefully.

## Test/Build Signals
Build signals include `CONFIG_KALLSYMS`, `CONFIG_KALLSYMS_ALL`, module-enabled builds, and function-descriptor architectures. Runtime signals include symbol formatting in stack traces, module symbol lookup, and permission checks for symbol address display.
