# Research: sources/linux/lib/test_fpu_glue.c

## Purpose
- Provides the loadable module and debugfs trigger for the kernel FPU selftest. Reading the debugfs file executes floating-point operations inside the kernel FPU critical section.

## Important APIs/Data Structures
- `test_fpu_get()` calls `kernel_fpu_begin()`, `test_fpu()`, and `kernel_fpu_end()`, then returns a debugfs numeric value.
- `DEFINE_DEBUGFS_ATTRIBUTE(test_fpu_fops, ...)` wires the read operation to debugfs.
- `test_fpu_init()` checks `kernel_fpu_available()` and creates `/sys/kernel/debug/selftest_helpers/test_fpu`.
- `test_fpu_exit()` removes the debugfs directory entry.

## Control Flow
- Module load fails with `-EINVAL` if kernel FPU use is unavailable.
- A debugfs read enters the kernel FPU context, runs the arithmetic implementation, exits the context, and reports success or the implementation error.
- Module unload removes the debugfs entry.

## Dependencies
- Depends on debugfs, module infrastructure, `<linux/fpu.h>`, and the local `test_fpu.h` declaration.
- Requires architecture support for kernel FPU save/restore.

## Integration Points
- Exposes a selftest helper file for userspace tests that want to exercise kernel FPU handling after userspace changes control registers.
- Integrates with `test_fpu_impl.c` for the actual arithmetic checks.

## Risks
- The debugfs file is created with `debugfs_create_file_unsafe`, so lifetime must remain tied to module ownership and removal.
- Incorrect architecture FPU save/restore can manifest as a kernel crash rather than a clean error return.

## Test/Build Signals
- Build signal is successful module compilation with debugfs and FPU APIs available.
- Runtime pass signal is reading the debugfs file returning `1` with status 0; failure is a read error or kernel fault.
