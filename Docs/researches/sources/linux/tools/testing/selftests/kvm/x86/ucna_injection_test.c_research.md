# Research: sources/linux/tools/testing/selftests/kvm/x86/ucna_injection_test.c

## Purpose
This test validates userspace injection of UCNA machine-check errors into guests. It checks both CMCI interrupt delivery and machine-check bank register recording when per-bank signaling is enabled or disabled.

## Important APIs/Data Structures
The main KVM APIs are `KVM_X86_GET_MCE_CAP_SUPPORTED`, `KVM_X86_SETUP_MCE`, and `KVM_X86_SET_MCE`. The test builds `struct kvm_x86_mce` with UCNA status, address, misc encoding, and bank number. Guest code reads and writes `MSR_IA32_MCx_CTL2`, `ADDR`, and APIC CMCI registers.

## Control Flow
The primary vCPU enables CMCI for the UCNA bank, syncs for first injection, records the address, disables CMCI, syncs for second injection, and records again. Host injects two UCNA errors and verifies only the first caused an interrupt but both were recorded. Two additional vCPUs verify `#GP` behavior when CMCI support is absent or reserved bits are written.

## Dependencies
The test requires MCE capability and `MCG_CMCI_P` support. It depends on xAPIC mapping, APIC exception handlers, and machine-check MSR emulation.

## Integration Points
It integrates KVM MCE setup/injection, local APIC CMCI delivery, guest MSR validation, and host access to guest globals through HVA translation.

## Risks
Bank number and status encodings are hardware-specific test assumptions. Missing CMCI support causes an intentional skip.

## Test/Build Signals
Success requires one CMCI interrupt for the first address, correct register exposure for both addresses, and expected guest `#GP` syncs for invalid CMCI control cases.
