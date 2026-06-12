# Research: sources/linux/tools/include/linux/kallsyms.h

## Purpose
Provides minimal kallsyms lookup and instruction-pointer printing support for tools.

## Important APIs/data structures
`KSYM_NAME_LEN`, forward `struct module`, `kallsyms_lookup`, and `print_ip_sym` with optional backtrace support.

## Control flow
`kallsyms_lookup` always returns `NULL`. With `HAVE_BACKTRACE_SUPPORT`, `print_ip_sym` resolves one address with `backtrace_symbols`, prints it, and frees the result; otherwise it is a no-op.

## Dependencies
Includes `linux/kernel.h`, `stdio.h`, `unistd.h`, and optionally `execinfo.h`/`stdlib.h`.

## Integration points
Supports lockdep or diagnostic tools that can tolerate missing kernel symbol lookup but may print userspace backtrace symbols.

## Risks
Symbol lookup is a stub. `print_ip_sym` assumes `backtrace_symbols` succeeds and dereferences the returned pointer.

## Test/build signals
Build with and without `HAVE_BACKTRACE_SUPPORT`; runtime smoke tests can call `print_ip_sym` on a known function address.
