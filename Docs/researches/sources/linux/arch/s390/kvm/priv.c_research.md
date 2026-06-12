# Research: sources/linux/arch/s390/kvm/priv.c

## Purpose
This file is the main emulator for privileged s390 guest instructions intercepted by KVM. It handles storage-key operations, prefix and PSW manipulation, STSI/STFL/STIDP, channel-I/O-related exits, PQAP/AP virtualization hooks, CMMA/ESSA, control-register loads/stores, and several time/protection instructions.

## Important APIs/Data Structures
The top-level dispatchers are `kvm_s390_handle_aa()`, `kvm_s390_handle_e3()`, `kvm_s390_handle_b2()`, `kvm_s390_handle_b9()`, `kvm_s390_handle_lctl()`, `kvm_s390_handle_stctl()`, `kvm_s390_handle_eb()`, `kvm_s390_handle_e5()`, and `kvm_s390_handle_01()`. Important helpers include `kvm_s390_skey_check_enable()`, `is_valid_psw()`, `handle_stsi()`, `handle_pqap()`, `handle_essa()`, and the IO helpers `handle_tpi()`/`handle_tsch()`. The file works mostly against `struct kvm_vcpu`, the SIE block, guest control registers, and lowcore or guest-memory buffers.

## Control Flow
Control flow is interception-driven: each handler validates privilege state, decodes operands from the SIE block, translates guest addresses through helper APIs, and either updates guest-visible state directly, injects a program interruption, retries the instruction, or exits to userspace with a populated `kvm_run` sub-structure. Several handlers lazily enable features like RI, GS, storage keys, or CMMA, then request an instruction retry. STSI and TSCH can deliberately switch to userspace processing with `-EREMOTE`, while unsupported or policy-controlled operations return `-EOPNOTSUPP`.

## Dependencies
The code depends heavily on `kvm-s390.h` helpers, guest-access helpers from `gaccess.h`, DAT/GMAP interfaces, AP crypto hooks, SCLP/sysinfo services, lowcore layout, and tracepoints from `trace.h`. It also relies on KVM MMU and SRCU locking rules for storage-key and ESSA paths.

## Integration Points
This file is a central integration node for the entire s390 KVM stack. It hands nested-SIE work to `vsie.c`, uses SIGP-related helpers from other KVM core code, exposes `kvm_s390_is_gpa_in_memslot()` for VFIO AP, and populates userspace exits for STSI and TSCH. Tracepoints in `trace.h` mirror many important paths.

## Risks
The file has a wide semantic surface and many architecture-specific edge cases. Risks include incorrect privilege/specification checks, guest-address translation mistakes, inconsistent retry behavior when enabling facilities lazily, and lock-sensitive MMU interactions in storage-key and ESSA handling. Userspace exit paths also need to preserve interrupt ordering and suppressing-exception semantics correctly.

## Test/Build Signals
Build coverage is broad because this is a core KVM object. Runtime signals come from guest boot and instruction execution on s390 VMs, STSI/STFL behavior, AP passthrough setups, CSS-enabled guests, migration/CMMA flows, and tracepoint output for intercepted instructions and special handlers.
