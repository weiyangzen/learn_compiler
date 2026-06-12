# Research: sources/linux/samples/kprobes/kretprobe_example.c

## Purpose

kretprobe sample module that measures execution time and return value of a probed function.

## Important APIs and Data Structures

Uses module parameter `func`, `struct kretprobe`, `entry_handler`, `ret_handler`, per-instance `struct my_data`, `ktime_get()`, `regs_return_value()`, `register_kretprobe()`, and `unregister_kretprobe()`.

## Control Flow

Init sets the target function name and registers a kretprobe with per-instance data and `maxactive=20`. Entry handler skips kernel threads and timestamps user-task calls; return handler computes elapsed nanoseconds and logs the return value. Exit unregisters and reports missed instances.

## Dependencies

Depends on kretprobes, ktime, scheduler current task state, register return-value helpers, and symbol resolution.

## Integration Points

Built with `CONFIG_SAMPLE_KRETPROBES`; default target is `kernel_clone`, giving process-creation timing examples.

## Risks

`maxactive` can be too low under concurrency; skipped kernel threads avoid missing `current->mm` but reduce coverage; target functions unsuitable for kretprobes can fail registration.

## Test and Build Signals

Build with kretprobe sample. Runtime signals are timing logs for target returns and low or zero `nmissed` on unload.
