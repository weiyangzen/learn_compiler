# Research: sources/linux/arch/powerpc/kvm/test-guest-state-buffer.c

## Purpose
Provides KUnit coverage for the guest-state-buffer library, including buffer allocation, element insertion, parser lookup, bitmap iteration, message callback wrappers, and a hostwide hypervisor counter fetch path.

## Important APIs/Data Structures
The file defines test cases such as `test_creating_buffer()`, `test_adding_element()`, `test_gs_parsing()`, `test_gs_bitmap()`, `test_gs_msg()`, `test_gs_hostwide_msg()`, and `test_gs_hostwide_counters()`. It also defines two callback-backed message payload structs and matching `kvmppc_gs_msg_ops` implementations to exercise `kvmppc_gsm_*` APIs.

## Control Flow
Early tests validate basic allocation and raw element encoding/decoding. Parsing and bitmap tests then verify that serialized elements can be indexed back by ID and that the flatten/unflatten bitmap iteration covers all expected ID ranges. Message tests construct include sets, serialize selected fields into buffers, clear the source data, and refresh it back from the buffer to verify callback plumbing. The final hostwide-counter test conditionally skips unless running on KVM HV pseries, then performs a real `kvmppc_gsb_recv()` and confirms the expected counter elements are present.

## Dependencies
Depends on KUnit, `asm/guest-state-buffer.h`, and `asm/kvm_ppc.h`. It exercises the implementation in `guest-state-buffer.c` and, for the hostwide path, hypervisor facilities behind `kvmhv_on_pseries()` and `plpar_guest_get_state()`.

## Integration Points
This is the direct test companion for `guest-state-buffer.c`. It also serves as example code for constructing `kvmppc_gs_msg_ops` callbacks and for combining include bitmaps with send/receive buffers.

## Risks
Coverage is strong for the buffer library but not exhaustive: it does not stress malformed buffers beyond length mismatches, concurrency, or large-scale buffer sizing edge cases. The hostwide-counter test is environment-dependent and may be skipped on many developer systems, reducing practical runtime coverage.

## Test/Build Signals
The file itself is the primary test/build signal for the guest-state-buffer subsystem. Successful KUnit execution should validate serialization, parsing, bitmap iteration, callback dispatch, and at least conditional hypervisor receive behavior.
