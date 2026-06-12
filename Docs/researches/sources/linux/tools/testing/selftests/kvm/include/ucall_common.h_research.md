# Research: sources/linux/tools/testing/selftests/kvm/include/ucall_common.h

## Purpose
Defines the common guest-to-host ucall ABI and convenience macros for synchronization, printf, done, and guest assertions.

## Important APIs/data structures
Ucall command enum, `UCALL_MAX_ARGS`, `UCALL_BUFFER_LEN`, `struct ucall`, arch hooks `ucall_arch_init()`, `ucall_arch_do_ucall()`, `ucall_arch_get_ucall()`, and common helpers `ucall()`, `ucall_fmt()`, `ucall_assert()`, `get_ucall()`, `ucall_init()`, and `ucall_nr_pages_required()`.

## Control flow
Guest macros allocate/fill a ucall and invoke the arch backend. Host code receives an architecture-specific KVM exit, calls `get_ucall()`, and handles sync, printf, done, or abort.

## Dependencies
Includes `test_util.h` and the architecture `ucall.h`.

## Integration points
Core communication layer for nearly all guest-running KVM selftests.

## Risks
Guest assertion metadata passes guest pointers for strings/files; host-side reporting must translate correctly. Arch backends must agree on exit reason and payload transport.

## Test/build signals
`GUEST_SYNC`, `GUEST_DONE`, and `REPORT_GUEST_ASSERT` behavior is a basic health signal for each architecture.
