# Research: sources/linux/tools/testing/selftests/kvm/s390/memop.c

## Purpose
This s390x selftest is a broad validation suite for `KVM_S390_MEM_OP`. It covers logical, absolute, SIDA, and absolute compare-exchange operations, storage-key protection, protection overrides, access-register mode, exception injection, invalid argument handling, and concurrent cmpxchg behavior.

## Important APIs/Data Structures
`struct mop_desc` is the test's internal descriptor and `ksmo_from_desc()` converts it to `struct kvm_s390_mem_op`. The `MOP` and `ERR_MOP` macros issue `KVM_S390_MEM_OP` through either VM or VCPU ioctls. Targets are `LOGICAL`, `SIDA`, `ABSOLUTE`, and `INVALID`; modes are `READ`, `WRITE`, and `CMPXCHG`. Shared aligned buffers `mem1` and `mem2` are guest-visible data sources and sinks.

## Control Flow
Host tests create a default VM and synchronize with guest stages. Simple copy tests write guest memory through MEM_OP, let guest code copy memory, then read back and compare. Key tests set storage keys in the guest, then exercise matching, mismatching, fetch-protected, and override cases. Cmpxchg tests validate success/failure semantics and alignment/size rules, including a concurrent guest/host bit-permutation stress loop. Error tests submit bad sizes, flags, addresses, keys, operations, access registers, SIDA requests in non-protected mode, and protection-failing operations, checking either errno or s390 exception code returns.

## Dependencies
The file depends on `KVM_CAP_S390_MEM_OP` and conditionally on `KVM_CAP_S390_MEM_OP_EXTENSION` feature bits for storage-key and cmpxchg extensions. It uses pthreads for concurrency, s390 storage-key instructions in guest code, KVM sync regs for CR0 override bits, and ucall synchronization.

## Integration Points
The suite integrates VM-level absolute memory operations with VCPU-level logical operations and guest code that mutates memory and keys. Exception injection writes a program new PSW into lowcore and validates TEID after the guest resumes. Access-register mode uses `run->psw_mask` to force KVM to honor guest AR state.

## Risks
The macro layer is dense, so descriptor fields such as `_gaddr_v`, `_set_flags`, `_ar`, and `_sida_offset` must be set carefully to test the intended path. Key-protection expected results depend on exact s390 semantics for access key 0, fetch protection, storage protection override, and fetch-protection override range limits. Concurrent cmpxchg is intentionally high-iteration and may be sensitive to timing.

## Test/Build Signals
The kselftest plan contains one result per test definition. Missing extension capabilities skip key or cmpxchg-specific tests. Failures report ioctl errno mismatches, unexpected protection exception codes, memory comparison mismatches, lost cmpxchg atomicity, or incorrect TEID termination bits.
