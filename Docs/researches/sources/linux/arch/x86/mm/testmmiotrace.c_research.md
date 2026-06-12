# Research: sources/linux/arch/x86/mm/testmmiotrace.c

## Purpose
This file is a destructive test module for mmiotrace. It maps a caller-specified MMIO range, performs patterned reads and writes of varying widths, optionally probes a far offset, and exercises repeated ioremap/iounmap reuse.

## Important APIs/data structures
- Module parameters: `mmio_address` and `read_far`.
- Test routines: `do_write_test()`, `do_read_test()`, `do_read_far_test()`, and `do_test_bulk_ioremapping()`.
- Module lifecycle: `init()` and `cleanup()`.

## Control flow
- Module load checks lockdown policy through `security_locked_down(LOCKDOWN_MMIOTRACE)`.
- If `mmio_address` is absent, initialization aborts.
- `init()` warns loudly, chooses either 16 KiB or 8 MiB mapping size depending on `read_far`, then runs the write test, readback validation, optional far read, and the bulk ioremap/iounmap stress loop.
- The bulk remap test intentionally forces RCU cleanup via `synchronize_rcu()` to surface double-free-style mmiotrace bugs.

## Dependencies
- Depends on module infrastructure, `ioremap()/iounmap()`, `ioread*()/iowrite*()`, `mmiotrace_printk()`, and security lockdown hooks.

## Integration points
- Intended to drive the mmiotrace subsystem and, indirectly, instruction-decoding paths like those declared in `pf_in.h`/implemented in `pf_in.c`.
- It is a standalone test module, unlike `cpa-test.c`, which is embedded into a core object.

## Risks
- The module is intentionally dangerous and writes arbitrary data into PCI/MMIO space. The source explicitly warns not to load it casually.
- Incorrect parameterization can corrupt devices or platform state.

## Test/build signals
- Build output is a loadable module.
- Runtime logs include `write test`, `read test`, `Read errors: ...`, and `All done.`.
- Failure signals include `could not ioremap` or lockdown rejection.
