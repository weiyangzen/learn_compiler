# Research: sources/linux/drivers/android/Kconfig

## Purpose
This Kconfig file defines the Android driver menu entries for Binder IPC, Binderfs, binder device naming, and Binder allocator KUnit tests, including the choice between the C and Rust Binder implementations.

## Important APIs/Data Structures
- `config ANDROID_BINDER_IPC` enables the classic Binder IPC driver and depends on `MMU` and `NET`.
- `config ANDROID_BINDER_IPC_RUST` enables the Rust Binder implementation and depends on `RUST`, `MMU`, and the C Binder option being disabled.
- `config ANDROID_BINDERFS` enables the Binder pseudo-filesystem and depends on the C Binder implementation.
- `config ANDROID_BINDER_DEVICES` sets the default comma-separated binder device list.
- `config ANDROID_BINDER_ALLOC_KUNIT_TEST` builds Binder allocator KUnit tests when KUnit and the C Binder driver are enabled.

## Control Flow
There is no runtime logic here. The file shapes which Binder implementation is present, whether binderfs is available, what default device-node names are compiled in, and whether Binder allocator tests build.

## Dependencies
- `MMU` and `NET` for the C Binder driver.
- `RUST` and mutual exclusion with `ANDROID_BINDER_IPC` for the Rust Binder driver.
- `ANDROID_BINDER_IPC` for binderfs and Binder allocator KUnit tests.
- `KUNIT` for tests.

## Integration Points
- `drivers/android/Makefile` consumes these symbols to select `binder.o`, `binderfs.o`, Rust Binder sources, or KUnit tests.
- The `ANDROID_BINDER_DEVICES` string becomes the default for the `binder.devices` parameter and directly affects device-node creation behavior.

## Risks
- The C and Rust Binder implementations are intentionally exclusive in this file, so configuration mistakes can silently build the wrong implementation.
- binderfs depends only on the C Binder implementation here; enabling the Rust Binder path alone does not imply binderfs support.

## Test/Build Signals
- Relevant coverage includes builds for C Binder, Rust Binder, binderfs-enabled Binder, and Binder allocator KUnit test configurations to ensure dependency edges are correct.
