# Research: sources/linux/mm/gup_test.h

## Purpose

`gup_test.h` defines the userspace-visible ioctl ABI and argument structures for the `gup_test.c` debugfs driver. It is the contract between test programs and the kernel GUP/PUP test entry point.

## Important APIs/Data Structures

- Benchmark/test ioctls: `GUP_FAST_BENCHMARK`, `PIN_FAST_BENCHMARK`, `PIN_LONGTERM_BENCHMARK`, `GUP_BASIC_TEST`, `PIN_BASIC_TEST`, and `DUMP_USER_PAGES_TEST`.
- Persistent long-term ioctls: `PIN_LONGTERM_TEST_START`, `PIN_LONGTERM_TEST_STOP`, and `PIN_LONGTERM_TEST_READ`.
- `struct gup_test` carries timing outputs, input address and size, per-call chunk size, raw `gup_flags`, test flags, and up to `GUP_TEST_MAX_PAGES_TO_DUMP` 1-based page indices.
- `struct pin_longterm_test` carries persistent pin start address, size, and flags.
- Flags: `GUP_TEST_FLAG_DUMP_PAGES_USE_PIN`, `PIN_LONGTERM_TEST_FLAG_USE_WRITE`, and `PIN_LONGTERM_TEST_FLAG_USE_FAST`.

## Control Flow

This header has no runtime control flow, but it shapes `gup_test.c` dispatch. The ioctl number selects whether `gup_test_ioctl()` routes to the benchmark worker or persistent long-term pin worker. For benchmark ioctls, userspace fills `addr`, `size`, `nr_pages_per_call`, `gup_flags`, `test_flags`, and optional dump indices; the kernel overwrites timing fields and adjusts `size` to the processed range. For long-term start/read/stop, userspace passes either `struct pin_longterm_test` or a destination address depending on the ioctl.

## Dependencies

The header depends on `<linux/types.h>` for fixed-width `__u32` and `__u64` types and on ioctl encoding macros available to kernel code that includes this file. It is consumed directly by `gup_test.c` and by matching userspace test code that must keep the same layout and command numbers.

## Integration Points

`gup_test.c` interprets every command and field defined here. Userspace selftests, debug tools, or manual reproducers use these definitions to benchmark GUP paths, request page dumps, and create/read persistent long-term pins. The raw `gup_flags` field bridges userspace test configuration to kernel `FOLL_*` behavior.

## Risks

- This is a stable-ish test ABI: changing ioctl numbers, structure field order, or field widths breaks existing test binaries.
- `gup_flags` is passed through to GUP validation; invalid or internal-only flags are rejected by the underlying API, but callers can still trigger warning paths.
- `which_pages` is 1-based, while kernel arrays are 0-based, so test code must follow the documented convention.
- `PIN_LONGTERM_TEST_READ` uses an `__u64` user address argument, which must be valid and large enough for the persistent pinned range.

## Test/Build Signals

Compile signals are structure layout agreement between this header, `gup_test.c`, and userspace test code. Runtime signals include successful ioctl decoding for all nine command numbers, correct copy-in/copy-out of `struct gup_test`, correct flag handling for dump and long-term tests, and no compat-ioctl layout issues when `compat_ptr_ioctl` is used.
