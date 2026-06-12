# Research: sources/linux/lib/tests/usercopy_kunit.c

## Purpose
This KUnit module tests kernel usercopy infrastructure, including legitimate copy paths, address-space rejection, zero scanning of user buffers, and `copy_struct_from_user()` compatibility semantics.

## Important APIs/Data Structures
`struct usercopy_test_priv` stores kernel memory, userspace memory, and size. Tests use `copy_to_user()`, `copy_from_user()`, `get_user()`, `put_user()`, `clear_user()`, `check_zeroed_user()`, `copy_struct_from_user()`, and `kunit_vm_mmap()`. `TEST_U64` is enabled only on architectures expected to support 64-bit user accesses.

## Control Flow
`usercopy_test_init()` skips non-MMU systems, allocates two pages of kernel memory, maps two pages of user memory, and stores both in `test->priv`. Valid tests copy a page round trip and exercise scalar get/put sizes. Invalid tests skip architectures where kernel/user address confusion is not meaningful, then assert kernel addresses are rejected and failed reads zero destinations. The zeroed-user test writes a patterned region crossing a page boundary and compares every subrange against `memchr_inv()` expectations. The struct-copy test checks equal, old-userspace smaller, new-userspace larger with nonzero tail, and new-userspace larger with zero tail.

## Dependencies
The file depends on KUnit, MMU-backed user mappings, uaccess APIs, memory protection flags, and architecture user access behavior.

## Integration Points
It registers suite `usercopy` with `.init`. It exercises both public usercopy APIs and the lower-level `check_zeroed_user()` implementation tested in `sources/linux/lib/usercopy.c`.

## Risks
Invalid-copy testing is architecture-sensitive and avoids cases that would intentionally crash under SMAP/PAN. Exhaustive subrange scanning is bounded to 1024 bytes to avoid soft lockups.

## Test/Build Signals
Passing tests show usercopy success, failure, zeroing, scalar access, and struct extension/truncation rules behave as expected on the current platform.
