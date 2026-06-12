# Research: sources/linux/tools/testing/selftests/kvm/include/x86/smm.h

## Purpose
Declares x86 System Management Mode helpers for KVM selftests.

## Important APIs/data structures
`SMRAM_SIZE`, `SMRAM_MEMSLOT`, `SMRAM_PAGES`, `setup_smram()`, and `inject_smi()`.

## Control flow
A test sets up SMRAM for a VM/vCPU with an SMI handler payload, then injects an SMI and observes SMM entry/exit behavior.

## Dependencies
Includes `kvm_util.h`; uses `PAGE_SIZE` from x86 processor definitions through the broader include environment.

## Integration points
Used by SMM-specific x86 KVM tests and interacts with VM memory slots and vCPU state helpers.

## Risks
SMRAM memslot numbering is special and must not collide with normal slots. Handler size and GPA placement must match SMM expectations.

## Test/build signals
Runtime SMM tests validate SMRAM setup, SMI injection, and guest handler execution.
