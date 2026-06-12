# Research: sources/linux/tools/testing/selftests/kvm/arm64/sea_to_user.c

## Purpose
`sea_to_user.c` tests `KVM_CAP_ARM_SEA_TO_USER`: when host APEI cannot claim a real synchronous external abort, KVM should exit to userspace with `KVM_EXIT_ARM_SEA`; userspace then injects a SEA back into the guest and verifies guest handling.

## Important APIs/data structures
EINJ sysfs/debugfs paths are defined by `EINJ_ETYPE`, `EINJ_ADDR`, `EINJ_MASK`, `EINJ_FLAGS`, `EINJ_NOTRIGGER`, and `EINJ_DOIT`. Guest memory is mapped in `[START_GVA, START_GVA + VM_MEM_SIZE)`, with the poisoned address `EINJ_GVA`. `translate_hva_to_hpa()` reads `/proc/self/pagemap`. `inject_uer()` programs EINJ. `run_vm()` validates `run->arm_sea` and injects a SEA via `vcpu_events_set()`.

## Control flow
`main()` requires `KVM_CAP_ARM_SEA_TO_USER`, installs a SIGBUS handler, creates a VM with a hugepage-backed test region and a guest DABT handler, enables the SEA-to-user cap, injects a recoverable uncorrectable memory error at the host physical address backing `EINJ_GVA`, and runs the vCPU. The first run should exit with `KVM_EXIT_ARM_SEA`; userspace validates ESR/FAR/GPA metadata, records whether FAR is invalid, injects a guest SEA, and resumes until guest done or assertion.

## Dependencies
The test depends on `test_util.h`, `kvm_util.h`, `processor.h`, `guest_modes.h`, EINJ firmware/kernel support, debugfs EINJ files, `/proc/self/pagemap`, hugepage backing source `VM_MEM_SRC_ANONYMOUS_HUGETLB_1GB`, SIGBUS handling, and KVM SEA-to-user UAPI.

## Integration points
`Makefile.kvm` builds it as `arm64/sea_to_user`. It bridges real platform error injection, KVM userspace exits, and guest exception injection, making it more environment-dependent than synthetic exception tests.

## Risks
The test can skip if EINJ firmware support, the EINJ module, or notrigger support is absent, or if host APEI claims the SEA and delivers SIGBUS. It uses `popen("echo ...")` to write EINJ entries and requires permissions. Hugepage availability and physical-address translation are common runtime blockers.

## Test/build signals
Pass includes a `KVM_EXIT_ARM_SEA` with expected ESR fields, optional valid GVA/GPA checks, guest SEA handler output, and final `UCALL_DONE`. Host SIGBUS with `BUS_MCEERR_AR` is treated as a skip.
