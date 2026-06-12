# Research: sources/linux/tools/testing/selftests/kvm/x86/cr4_cpuid_sync_test.c

## Purpose
Verifies KVM keeps CPUID.OSXSAVE synchronized with CR4.OSXSAVE as observed by a running guest.

## Important APIs/Data Structures
Uses `X86_FEATURE_XSAVE`, `X86_FEATURE_OSXSAVE`, CR4 helpers, `vcpu_sregs_get()`, `vcpu_sregs_set()`, and a magic port `0x80` to request host-side CR4 mutation.

## Control Flow
The guest asserts CR4.OSXSAVE and CPUID.OSXSAVE are initially set. It then emits an `out` to the magic port, immediately executes CPUID in inline assembly, and restores CR4 without using AVX while OSXSAVE is clear. The host traps the port I/O, clears CR4.OSXSAVE through `sregs`, resumes the guest, and later handles the final ucall.

## Dependencies
Requires host/KVM XSAVE support and x86 selftest guest/ucall infrastructure.

## Integration Points
Exercises the relationship between KVM's CR4 state, CPUID emulation, guest inline assembly, and host `KVM_SET_SREGS`.

## Risks
Inline assembly must avoid compiler-generated XSAVE-dependent instructions while CR4.OSXSAVE is clear. The test is skipped on systems without XSAVE.

## Test/Build Signals
Passes when the guest sees OSXSAVE clear during the forced CPUID and restored afterward, ending with `UCALL_DONE`.
