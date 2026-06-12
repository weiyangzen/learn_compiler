# Research: sources/linux/mm/kasan/Makefile

## Purpose
`mm/kasan/Makefile` defines how the KASAN runtime, mode-specific code, and KUnit tests are built. It also disables instrumentation and tracing that would recursively instrument the sanitizer itself.

## Important APIs and Data Structures
The key build variables are `KASAN_SANITIZE := n`, `UBSAN_SANITIZE := n`, and `KCOV_INSTRUMENT := n`. `CC_FLAGS_KASAN_RUNTIME` disables stack protector, branch profiling, and optionally GCC stack conservation. Per-object `CFLAGS_*` apply those runtime flags to common, generic, init, quarantine, report, shadow, hardware-tags, and software-tags objects. `CFLAGS_KASAN_TEST` and `RUSTFLAGS_kasan_test_rust.o` configure sanitizer instrumentation for tests.

## Control Flow
The build first removes ftrace flags from sanitizer objects, then assigns runtime CFLAGS to every KASAN runtime translation unit. It adjusts test flags based on whether the compiler prefixes KASAN-instrumented memintrinsics. Object lists are then selected by Kconfig: common report code is always built into KASAN, generic mode adds `init.o`, `generic.o`, `report_generic.o`, `shadow.o`, and `quarantine.o`; hardware tag mode adds `hw_tags.o`, hardware reports, tag support, and shared tag reporting; software tag mode adds init, shadow, SW tags, and tag reporting. KUnit test composition optionally includes Rust.

## Dependencies
The Makefile depends on Kbuild variables such as `CONFIG_KASAN_GENERIC`, `CONFIG_KASAN_HW_TAGS`, `CONFIG_KASAN_SW_TAGS`, `CONFIG_KASAN_KUNIT_TEST`, `CONFIG_RUST`, `CFLAGS_KASAN`, `RUSTFLAGS_KASAN`, and compiler feature checks.

## Integration Points
This file is the glue between the Kconfig-selected sanitizer mode and the C/Rust files in `mm/kasan`. It ensures the runtime is not instrumented by itself while `kasan_test_c.o` and `kasan_test_rust.o` are intentionally instrumented to validate compiler and runtime behavior.

## Risks
Forgetting to remove ftrace, sanitizer, UBSAN, or KCOV instrumentation from runtime objects can cause recursion, boot failures, or invalid reports. Incorrect mode object selection can omit required shadow, tag, report, or quarantine code. Test memintrinsic flags must match compiler behavior or KUnit tests may get false negatives.

## Test and Build Signals
The build matrix is the main signal: generic, SW tags, HW tags, KUnit-only, module, built-in, Rust enabled, and Rust disabled configurations should all resolve the expected object lists. KASAN KUnit registration depends on `obj-$(CONFIG_KASAN_KUNIT_TEST) += kasan_test.o`.
