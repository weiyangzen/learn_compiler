# Research: sources/linux/tools/testing/selftests/kvm/x86/monitor_mwait_test.c

## Purpose
Tests MONITOR/MWAIT emulation and CPUID behavior under combinations of disabled quirks, CPUID.MWAIT, and `MSR_IA32_MISC_ENABLE.MWAIT`.

## Important APIs/Data Structures
Uses `KVM_CAP_DISABLE_QUIRKS2`, `KVM_X86_QUIRK_MWAIT_NEVER_UD_FAULTS`, `KVM_X86_QUIRK_MISC_ENABLE_NO_MWAIT`, `MSR_IA32_MISC_ENABLE`, `X86_FEATURE_MWAIT`, and kselftest plan reporting.

## Control Flow
`main()` iterates all testcase bit combinations, creates a fresh VM, enables selected disabled quirks, adjusts guest CPUID.MWAIT when the combination is valid, and runs the guest. The guest updates MISC_ENABLE.MWAIT, verifies CPUID reflects expected state, executes safe MONITOR and MWAIT instructions, and asserts they #UD only when both MWAIT is disabled and the never-fault quirk is disabled.

## Dependencies
Requires host MWAIT support and `KVM_CAP_DISABLE_QUIRKS2`.

## Integration Points
Combines MSR-driven CPUID updates, quirk configuration, guest safe-instruction wrappers, and kselftest result output.

## Risks
Some combinations are skipped because CPUID and MISC_ENABLE state would be inconsistent without the update quirk.

## Test/Build Signals
The test declares a 12-case plan; each valid case reports pass after `UCALL_DONE`.
