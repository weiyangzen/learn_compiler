# Research: sources/linux/tools/include/nolibc/stackprotector.h

## Purpose

`stackprotector.h` provides the symbols required when nolibc code is compiled with stack protector enabled.

## Important APIs and Data Structures

Important symbols are `__stack_chk_fail()`, `__stack_chk_fail_local()`, global weak `__stack_chk_guard`, and `__stack_chk_init()`. When stack protector is not enabled, `__stack_chk_init()` is an empty inline.

## Control Flow

When a canary check fails, the fail functions call `abort()` and never return. At startup, `__stack_chk_init()` initializes the guard value, using available entropy paths and avoiding stack-protected code for the initializer itself.

## Dependencies

The header includes `compiler.h`, `sys.h`, and `stdlib.h`, using `__no_stack_protector`, syscall helpers, and `abort()`.

## Integration Points

`crt.h` calls `__stack_chk_init()` before invoking constructors or `main()`. Compiler-emitted stack protector checks resolve to the symbols defined here in freestanding nolibc binaries.

## Risks

The guard must be initialized before protected functions run. The fail path must not depend on unsafe stack-protected recursion. Entropy fallback quality affects hardening but must still work in tiny static programs.

## Test and Build Signals

Signals include builds with `-fstack-protector`, symbol resolution without libc, startup tests that initialize the guard, and deliberate canary-failure tests that terminate through `abort()`.
