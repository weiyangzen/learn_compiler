# Research: sources/linux/samples/livepatch/livepatch-sample.c

## Purpose

Basic livepatch sample that replaces `/proc/cmdline` output with a fixed string.

## Important APIs and Data Structures

Uses `struct klp_func` targeting `cmdline_proc_show`, `struct klp_object` for vmlinux, `struct klp_patch`, replacement `livepatch_cmdline_proc_show()`, `klp_enable_patch()`, and livepatch module metadata.

## Control Flow

Init enables a patch that maps the old vmlinux function to the replacement. The replacement writes `this has been live patched` through `seq_printf()`. Exit is empty because livepatch disablement is coordinated through livepatch sysfs before removal.

## Dependencies

Depends on livepatch core, seq_file, symbol availability for `cmdline_proc_show`, and module livepatch metadata.

## Integration Points

Built with `CONFIG_SAMPLE_LIVEPATCH`; users enable by loading the module and disable through `/sys/kernel/livepatch/livepatch_sample/enabled`.

## Risks

Function-name coupling to vmlinux internals is fragile; removing a livepatch requires disabling it first; the sample intentionally changes a user-visible proc file.

## Test and Build Signals

Build with livepatch. Runtime signal is `/proc/cmdline` returning the fixed string while enabled and original output after disabling.
