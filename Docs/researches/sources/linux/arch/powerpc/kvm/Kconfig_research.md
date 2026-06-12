# Research: sources/linux/arch/powerpc/kvm/Kconfig

## Purpose
This file defines the configuration surface for PowerPC KVM. It selects which Book3S and BookE virtualization modes can be built, which helper subsystems get pulled in, and which optional timing, PMU, interrupt-controller, and nested-workaround features are exposed to kernel builders.

## Important APIs/data structures
The main objects are Kconfig symbols rather than C APIs. Key symbols include `KVM_BOOK3S_32`, `KVM_BOOK3S_64`, `KVM_BOOK3S_64_HV`, `KVM_BOOK3S_64_PR`, `KVM_BOOK3S_HV_PMU`, `KVM_XICS`, and `KVM_XIVE`, plus internal capability markers such as `KVM_BOOK3S_PR_POSSIBLE` and `KVM_BOOK3S_HV_POSSIBLE`.

## Control flow
The file starts under `menuconfig VIRTUALIZATION`, defines the base `KVM` dependency chain, then layers architecture variants and feature options on top. `select` clauses pull in required common KVM pieces, MMIO support, hash MMU support, VFIO, TCE IOMMU support, and timing or PMU helpers. Help text also encodes semantic constraints, for example PR mode being hash-only and HV mode requiring POWER7+ hypervisor support.

## Dependencies
Dependencies reference many platform symbols outside this directory, including `PPC_BOOK3S_32`, `PPC_BOOK3S_64`, `PPC_POWERNV`, `DEBUG_FS`, `PPC_XIVE_NATIVE`, `IOMMU_SUPPORT`, and `PPC_TRANSACTIONAL_MEM`. The file also sources `virt/kvm/Kconfig`.

## Integration points
These symbols drive object selection in `arch/powerpc/kvm/Makefile` and gate entire runtime paths in the C and assembly sources. They also affect host behavior outside KVM itself, such as disabling SCV or AIL in specific PR-on-pseries cases described in the help text.

## Risks
Incorrect dependency or `select` logic can produce illegal object combinations, missing runtime support, or subtle platform regressions. Some symbols are intentionally internal booleans, so changing them without adjusting the Makefile or source `#ifdef`s can produce partially configured builds that compile but do not behave correctly.

## Test/build signals
The primary signals are Kconfig resolution and successful `allyesconfig` or targeted platform builds across Book3S 32-bit, Book3S 64-bit PR/HV, and BookE variants. Runtime checks should confirm that expected devices and features such as `/dev/kvm`, XICS/XIVE support, or the `kvm-hv` PMU appear only for the configurations described here.
