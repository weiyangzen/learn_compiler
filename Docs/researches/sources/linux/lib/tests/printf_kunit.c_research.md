# Research: sources/linux/lib/tests/printf_kunit.c

## Purpose
This file tests kernel `vsnprintf()` and related formatting paths across basic strings/numbers, pointer extensions, resources, ranges, network addresses, dentries, time/date values, bitmaps, flags, error pointers, firmware nodes, and fourcc values.

## Important APIs/Data Structures
- `test_buffer` points inside `alloced_buffer` with padding before and after to catch overwrites.
- `do_test()` validates return length, NUL termination, expected bytes, and no writes outside the requested buffer.
- `__test()` runs each format through full-size, random truncated-size, zero-size `vsnprintf()`, and `kvasprintf()`.
- `test_dentry[]`, `struct page_flags_test`, and `struct fourcc_struct` provide local fixtures for specialized `%p*` formats.

## Control Flow
`printf_suite_init()` allocates the padded buffer and resets `total_tests`. Each KUnit case calls `test()` or helper wrappers to compare exact output. Pointer hashing tests skip when pointer hashing is disabled or CRNG state produces the placeholder. The fwnode case registers a temporary software-node hierarchy and unregisters it after checks. Suite exit frees the buffer and logs the total number of subtests.

## Dependencies
The file depends on KUnit, `vsnprintf`, `kvasprintf`, random numbers, printk formatting extensions, bitmap helpers, dentries, sockets, IPv4/IPv6 types, memory flags, page flags, resource/range formatting, RTC/time types, and software node APIs.

## Integration Points
The suite is registered as `printf`. It is a central regression test for kernel-specific format strings, especially `%p` extensions consumed by drivers and core diagnostics.

## Risks
Several cases are placeholders with empty bodies (`symbol_ptr`, `kernel_ptr`, `addr`, `escaped_str`, `struct_va_format`, `struct_clk`, `netdev_features`). Pointer hash output can be nondeterministic, so tests compare properties or reuse observed hash output. Some outputs document current kernel behavior even when it differs from POSIX/C99.

## Test/Build Signals
Build success proves all tested format strings satisfy compile-time format checking. Runtime pass signals include no padding corruption, correct return lengths, exact formatted outputs, and successful temporary fwnode registration where available.
