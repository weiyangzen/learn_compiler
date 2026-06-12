# Research: sources/linux/arch/s390/lib/Makefile

## Purpose
This Makefile defines which s390-specific library objects are built into the architecture support code and which optional test or mitigation objects are included under specific Kconfig options.

## Important APIs/Data Structures
The important “APIs” here are the build variables: `lib-y`, `obj-y`, and conditional `lib-/obj-$(CONFIG_...)` assignments. It selects core library objects such as `delay.o`, `string.o`, `uaccess.o`, `find.o`, `spinlock.o`, `tishift.o`, `csum-partial.o`, and `mem.o`, plus optional probe helpers and KUnit-style selftests.

## Control Flow
Control flow is Kbuild evaluation. Core objects are always included, while probes, error injection, expoline thunks, unwind tests, module sanity tests, and kprobe tests are added only when their corresponding configs are enabled. `KASAN_SANITIZE_uaccess.o := n` explicitly disables KASAN instrumentation for `uaccess.o`.

## Dependencies
It depends on the s390 architecture Kconfig matrix, Kbuild conventions, and the existence of all referenced source/object files. Some objects also imply subsystem support, such as kprobes, uprobes, function error injection, or dynamic unwind support.

## Integration Points
This file is the build-time integration hub for the `arch/s390/lib` sources listed in this work item. It connects the library primitives and test modules to the wider kernel image or module build.

## Risks
Misconfigured object lists can silently drop architecture support routines or produce missing-symbol failures only under specific configs. The explicit KASAN exclusion for `uaccess.o` is significant; removing it would likely create false positives because that file intentionally accesses user-space address spaces.

## Test/Build Signals
Successful Kbuild resolution under varying configs is the main signal. Enabling `CONFIG_S390_UNWIND_SELFTEST`, `CONFIG_S390_KPROBES_SANITY_TEST`, or module sanity configs should pull in the corresponding test objects.
