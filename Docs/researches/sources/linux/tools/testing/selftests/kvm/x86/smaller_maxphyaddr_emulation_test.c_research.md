# Research: sources/linux/tools/testing/selftests/kvm/x86/smaller_maxphyaddr_emulation_test.c

## Purpose
This test verifies KVM behavior when `allow_smaller_maxphyaddr` lets the guest advertise a smaller physical address width than the host. It specifically checks instruction emulation on an EPT violation caused by a guest PTE bit that is illegal for the guest but legal for hardware.

## Important APIs/Data Structures
The file uses `KVM_CAP_SMALLER_MAXPHYADDR`, `KVM_CAP_EXIT_ON_EMULATION_FAILURE`, `vcpu_set_cpuid_property(... X86_PROPERTY_MAX_PHY_ADDR ...)`, and helpers from `flds_emulation.h`. Constants define a test GVA/GPA mapping and force bit `MAXPHYADDR` into the guest PTE.

## Control Flow
`main()` creates a VM, sets guest MAXPHYADDR to 36, enables exit-on-emulation-failure, maps one test page, and sets a reserved guest-physical-address bit in the PTE. Guest code executes an `flds` memory instruction through `kvm_asm_safe_ec()`. With TDP enabled, KVM exits to userspace on unsupported `flds` emulation and the host skips the instruction; without TDP, the guest should directly observe `#PF` with the reserved-bit error code.

## Dependencies
It depends on smaller-MAXPHYADDR capability, exit-on-emulation-failure capability, x86 paging helpers, `flds_emulation.h`, and whether KVM is using TDP.

## Integration Points
The integration point is KVM's MMU/emulator boundary when TDP hardware accepts an address bit that guest CPUID says is reserved, forcing KVM to emulate and report unsupported emulation cleanly.

## Risks
This test is sensitive to KVM MMU mode. The TDP path expects an emulation-failure exit for `flds`, while the non-TDP path expects an in-guest reserved-bit page fault.

## Test/Build Signals
Success is guest completion after either host-handled `flds` emulation failure on TDP or guest-observed `#PF(RSVD)` without TDP. Failures are unexpected exits, missing emulation-failure handling, or wrong page-fault vector/error code.
