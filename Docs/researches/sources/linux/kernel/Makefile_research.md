# Research: sources/linux/kernel/Makefile

## Purpose

`kernel/Makefile` is the build manifest for core Linux kernel objects and subdirectories. It maps configuration symbols to object files, applies instrumentation/sanitizer exceptions, and defines generated artifacts such as embedded kernel config and kheaders archives.

## Important APIs and Data Structures

- `obj-y` lists always-built core objects such as `fork.o`, `panic.o`, `exit.o`, `workqueue.o`, `pid.o`, `async.o`, and many subdirectories.
- `obj-$(CONFIG_*)` conditionally includes feature objects, including `acct.o`, `audit.o`, `auditfilter.o`, `audit_watch.o`, `audit_fsnotify.o`, `audit_tree.o`, kexec/crash files, tracing, BPF, seccomp, cgroups, namespace files, and test objects.
- Per-object flags disable or adjust instrumentation for files such as `softirq.o`, `extable.o`, `stacktrace.o`, `kcov.o`, and `kstack_erase.o`.
- Build rules generate `config_data.gz` for IKCONFIG and `kheaders_data.tar.xz` for IKHEADERS.

## Control Flow

Kbuild expands `obj-y` and `obj-m` style variables according to configuration. Core subdirectories are entered through `obj-y += sched/`, `locking/`, `power/`, and others. Generated targets use `filechk` and custom commands to produce config and kheaders data before compiling dependent objects.

## Dependencies

The file depends on a broad set of Kconfig symbols, compiler feature checks, sanitizer variables, ftrace flags, generated Kconfig paths, source/object tree variables, and Kbuild helper macros such as `if_changed`, `filechk`, and `cmd_and_savecmd`.

## Integration Points

This Makefile integrates all listed kernel sources in this work item: `async.o` is always built, `acct.o` depends on `CONFIG_BSD_PROCESS_ACCT`, `audit.o` and `auditfilter.o` depend on `CONFIG_AUDIT`, and `audit_watch.o`, `audit_fsnotify.o`, and `audit_tree.o` depend on `CONFIG_AUDITSYSCALL`. Kexec and crash Kconfig symbols map to their corresponding object files here.

## Risks

Incorrect conditional object selection can silently omit required implementation files or include code without its dependency symbols. Instrumentation exceptions are safety-sensitive: enabling coverage, sanitizer, or ftrace on low-level paths like softirq/kcov can cause recursion, overhead, or invalid noinstr behavior. Generated header rules rely on source/object tree path assumptions and symlink tracking.

## Test and Build Signals

Build signals are the presence or absence of expected object files under different configs, successful generation of `config_data.gz` and `kheaders_data.tar.xz`, and absence of sanitizer/instrumentation recursion. Feature signals include audit objects building only under audit configs, process accounting only under `CONFIG_BSD_PROCESS_ACCT`, and kexec/crash objects matching `Kconfig.kexec`.
