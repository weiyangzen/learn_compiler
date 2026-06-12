# Research: sources/linux/tools/testing/selftests/kvm/include/x86/mce.h

## Purpose
Defines x86 Machine Check Architecture constants used by KVM MCE selftests.

## Important APIs/data structures
`MCG_CTL_P`, `MCG_SER_P`, `MCG_LMCE_P`, `MCG_CMCI_P`, `KVM_MAX_MCE_BANKS`, `MCG_CAP_BANKS_MASK`, `MCI_STATUS_*`, `MCM_ADDR_PHYS`, and `MCI_CTL2_CMCI_EN`.

## Control flow
Tests use these masks to construct or inspect MCE capability/status MSRs and inject or validate machine-check state.

## Dependencies
Requires bit macros such as `BIT_ULL` from included kernel headers in the consuming context.

## Integration points
Included by x86 MCE tests and used with MSR helpers in `processor.h`.

## Risks
Constants are architectural ABI; wrong bit positions produce invalid MCE injection or false capability checks.

## Test/build signals
Runtime MCE tests validate bank counts, status bits, CMCI behavior, and KVM MSR handling.
