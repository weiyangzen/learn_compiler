# Research: sources/linux/drivers/misc/kgdbts.c

## Purpose

This file implements the KGDB test suite as a fake KGDB I/O module. It simulates a remote GDB client to validate KGDB breakpoints, hardware watchpoints, single stepping, bad memory reads, NMI entry, and repeated breakpoint handling in kernel code paths.

## Important APIs/Data Structures

- `kgdbts_io_ops` implements `struct kgdb_io` callbacks for `read_char`, `write_char`, and exception entry/exit hooks.
- `struct test_struct` describes scripted GDB packets, expected responses, and optional get/put handlers.
- `struct test_state ts` tracks the active script, index, runner, and validator.
- Test scripts include `plant_and_detach_test`, `sw_breakpoint_test`, `bad_read_test`, `singlestep_break_test`, `do_kernel_clone_test`, `sys_open_test`, hardware breakpoint/watchpoint tests, and `nmi_sleep_test`.
- Packet helpers `fill_get_buf()`, `validate_simple_test()`, and `run_simple_test()` generate and validate GDB remote-protocol packets.
- Breakpoint helpers build `Z0`/`z0`, `Z1`/`z1`, `Z2`/`z2`, and `Z4`/`z4` packets using symbol addresses resolved by `lookup_addr()`.
- Module parameter `kgdbts` controls configuration and runtime invocation.

## Control Flow

- Boot setup or the module parameter fills `config`; `device_initcall(init_kgdbts)` calls `configure_kgdbts()` when configured.
- Configuration first runs an early plant-and-detach safety test, registers the fake KGDB I/O module, then calls `kgdbts_run_tests()`.
- Each test initializes `ts`, triggers `kgdb_breakpoint()`, and lets KGDB call back into `kgdbts_get_char()` and `kgdbts_put_char()` as if a debugger were attached.
- Put handlers parse register packets, verify instruction pointers, rewrite PC for breakpoints where required, emulate single step on architectures that need it, and repeat optional stress tests.
- Long-running `kernel_clone` and `do_sys_openat2` tests spawn a thread that unregisters the KGDB I/O module after the final detach acknowledgment.

## Dependencies

- KGDB core, architecture KGDB operations, GDB register conversion helpers, breakpoint size definitions, kallsyms lookup, kthreads, NMI watchdog touch points, and syscall/task symbols.
- Architecture conditionals adjust single-step emulation and breakpoint offset behavior.
- The test assumes debugger packet semantics from the GDB remote serial protocol.

## Integration Points

- Invoked at boot with `kgdbts=... kgdbwait` or at runtime by writing to `/sys/module/kgdbts/parameters/kgdbts`.
- Exercises KGDB's public I/O module registration interface and exception hooks.
- Optional stress modes integrate with normal kernel activity by repeatedly breaking at `kernel_clone` or `do_sys_openat2`.

## Risks

- Tests intentionally manipulate breakpoints, registers, and faulting memory reads; they are not safe as ordinary diagnostics on production systems.
- Symbol-name dependencies such as `do_sys_openat2` and `kernel_clone` can break if kernel internals change.
- Global state means only one test run can be configured at a time; reentry returns `-EBUSY`.
- Single-step emulation is architecture-sensitive and can produce false failures if PC adjustment rules change.

## Test/Build Signals

- Build signal: KGDB test configuration compiles this file and resolves architecture KGDB helpers.
- Success signal: configured test runs unregister the KGDB I/O module and clear `configured` back to zero.
- Failure signal: `eprintk()` emits a KGDBTS error and triggers `WARN_ON(1)`.
- Runtime coverage signals include successful software/hardware breakpoint tests, bad memory read `E*` responses, single-step iterations, and optional final-ack cleanup for repeated tests.
