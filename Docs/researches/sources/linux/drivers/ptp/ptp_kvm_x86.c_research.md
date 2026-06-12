# Research: sources/linux/drivers/ptp/ptp_kvm_x86.c

## Purpose

This file implements the x86 backend for the KVM virtual PTP clock. It uses the `KVM_HC_CLOCK_PAIRING` hypercall to obtain host wall-clock time paired with a TSC sample and converts that sample into the guest KVM clock domain for cross-timestamping.

## Important APIs/Data Structures

- `clock_pair_gpa` stores the guest physical address passed to the KVM clock-pairing hypercall.
- `clock_pair_glbl` is the normal shared pairing buffer; encrypted-memory guests use a decrypted allocated page instead.
- `clock_pair` points at the active `struct kvm_clock_pairing` buffer.
- `kvm_arch_ptp_init()`, `kvm_arch_ptp_exit()`, `kvm_arch_ptp_get_clock()`, and `kvm_arch_ptp_get_crosststamp()` implement the common KVM PTP architecture hook contract.

## Control Flow

- Initialization verifies `kvm_para_available()`, chooses a global or decrypted page-backed pairing buffer, computes its GPA, confirms pvclock CPU0 data exists, and probes `KVM_HC_CLOCK_PAIRING`.
- If the hypercall reports `-KVM_ENOSYS`, the backend reports `-EOPNOTSUPP`.
- `kvm_arch_ptp_get_clock()` invokes the clock-pairing hypercall and copies `sec`/`nsec` from the shared buffer.
- `kvm_arch_ptp_get_crosststamp()` reads the current CPU pvclock version, performs the hypercall, copies host wall-clock time, converts the returned TSC with `__pvclock_read_cycles()`, and retries if pvclock data changed.
- Exit re-encrypts and frees the temporary page for encrypted-memory guests.

## Dependencies

- x86 pvclock and kvmclock helpers from `asm/pvclock.h` and `asm/kvmclock.h`.
- KVM paravirtual hypercall UAPI definitions from `uapi/asm/kvm_para.h` and `uapi/linux/kvm_para.h`.
- Confidential-computing memory attribute helpers through `cc_platform_has()` and `set_memory_decrypted()/set_memory_encrypted()`.
- The common KVM PTP driver consumes this backend through `linux/ptp_kvm.h`.

## Integration Points

- The backend supplies `CSID_X86_KVM_CLK` to the common cross-timestamp path.
- It integrates with encrypted guest support by ensuring the hypervisor-visible clock-pairing buffer is decrypted.
- It uses CPU-local pvclock state, so common code disables preemption around cross-timestamp reads.

## Risks

- Encrypted-memory setup has a sensitive allocation/decryption/unwind path; forgetting to restore encryption on exit would be a platform bug.
- Cross-timestamp correctness depends on pvclock version retry and stable interpretation of the returned TSC.
- Hypercall failures are rate-limited but translated to `-EOPNOTSUPP`, making transient host issues look like unsupported operation to userspace.
- Initialization calls `kvm_arch_ptp_exit()` on several failures; exit must tolerate partially initialized state.

## Test/Build Signals

- Build signal: requires x86 KVM paravirtual clock and memory attribute support.
- Initialization signal: a KVM guest with clock-pairing support should register the common KVM PTP clock; older hosts should cleanly return unsupported.
- Runtime signal: repeated PHC reads should update from `KVM_HC_CLOCK_PAIRING`, and precise offset ioctls should report an x86 KVM clocksource counter.
- Confidential guest signal: encrypted-memory guests should allocate a decrypted page and free/re-encrypt it at module exit.
