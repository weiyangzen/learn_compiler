# Research: sources/linux/tools/testing/selftests/kvm/lib/ucall_common.c

## Purpose
Implements architecture-independent ucall management, allowing guest code to communicate structured events, assertions, formatted messages, and completion signals to the host test harness.

## Important APIs/Data Structures
- `struct ucall_header` contains an `in_use` bitmap and per-vCPU `struct ucall` storage.
- `ucall_nr_pages_required()` computes backing pages for the pool.
- `ucall_init()` allocates shared guest memory, initializes per-vCPU ucall slots, writes the guest global `ucall_pool`, and calls architecture initialization.
- Guest-side senders are `ucall()`, `ucall_fmt()`, and `ucall_assert()`.
- Host-side receiver is `get_ucall()`.

## Control Flow
Initialization allocates shared VM memory, maps host pointers for each ucall slot, and publishes the guest virtual address to the guest global. Guest senders allocate a free slot with atomic bitmap operations, populate command, args, and optional formatted buffer, call `ucall_arch_do_ucall()`, then free the slot. If allocation fails, the guest emits a bare architecture ucall with `GUEST_UCALL_FAILED`. Host `get_ucall()` asks the arch layer for the address, copies the ucall contents, completes I/O exits, or returns an empty ucall when no ucall occurred.

## Dependencies
Includes Linux bitmap and atomic helpers plus `kvm_util.h` and `ucall_common.h`. It depends on architecture hooks `ucall_arch_init()`, `ucall_arch_do_ucall()`, and `ucall_arch_get_ucall()`, plus VM shared allocation and guest formatting helpers.

## Integration Points
All listed tests that use `GUEST_SYNC`, `GUEST_DONE`, `GUEST_ASSERT`, or `GUEST_PRINTF` depend on this layer. The x86-specific ucall file supplies the port-I/O transport for this common allocator and decoder.

## Risks
The pool is sized by `KVM_MAX_VCPUS`; unexpected concurrent ucall pressure can exhaust slots and cause the special allocation-failure signal. The `ucall_pool` global must not be accessed from host code after being written as a guest global. Host code must call `vcpu_run_complete_io()` after ucall exits, which `get_ucall()` handles only when the arch layer returns an address.

## Test/Build Signals
Build requires the architecture ucall hooks to be present. Runtime signal is successful decoding of `UCALL_SYNC`, `UCALL_DONE`, `UCALL_PRINTF`, and `UCALL_ABORT` in the individual tests.
