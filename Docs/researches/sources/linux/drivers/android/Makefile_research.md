# Research: sources/linux/drivers/android/Makefile

## Purpose
This Makefile selects which Android driver objects and subdirectories are built from the Kconfig choices in `drivers/android/Kconfig`.

## Important APIs/Data Structures
- `ccflags-y += -I$(src)` adds the local include path, noted as necessary for trace events.
- `obj-$(CONFIG_ANDROID_BINDERFS) += binderfs.o` builds binderfs.
- `obj-$(CONFIG_ANDROID_BINDER_IPC) += binder.o binder_alloc.o binder_netlink.o` builds the C Binder implementation and support objects.
- `obj-$(CONFIG_ANDROID_BINDER_ALLOC_KUNIT_TEST) += tests/` includes Binder allocator tests.
- `obj-$(CONFIG_ANDROID_BINDER_IPC_RUST) += binder/` includes the Rust Binder subdirectory.

## Control Flow
There is no runtime control flow. This file is the build-time composition layer for the Android Binder subsystem.

## Dependencies
- Directly driven by the Binder-related Kconfig symbols.
- The Rust implementation is built from a subdirectory, while the C implementation is built from individual objects.

## Integration Points
- The Makefile determines which Binder implementation enters the final kernel image and whether binderfs, netlink support, and allocator tests are compiled alongside it.
- The local include path indicates the Android driver sources share headers or trace-event definitions from the current source directory.

## Risks
- The C and Rust implementations are structurally different build paths; configuration coverage is required to catch missing include or object dependency issues.
- binderfs is built as a separate object and depends on the C Binder path being configured correctly upstream.

## Test/Build Signals
- Useful build coverage includes `CONFIG_ANDROID_BINDER_IPC=y`, `CONFIG_ANDROID_BINDER_IPC_RUST=y`, `CONFIG_ANDROID_BINDERFS=y`, and the KUnit test path to verify each object set is selected as intended.
