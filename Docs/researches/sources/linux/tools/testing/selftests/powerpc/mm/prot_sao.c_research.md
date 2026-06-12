# Research: sources/linux/tools/testing/selftests/powerpc/mm/prot_sao.c

## Purpose
Tests whether mappings with Strong Access Ordering protection (`PROT_SAO`) are accepted or rejected according to hardware support.

## Important APIs/Data Structures
Defines `SIZE`, `test_prot_sao()`, and `main()`. Uses HWCAP checks for SAO-related capability.

## Control Flow
The test checks CPU capability, tries to create or protect a mapping with `PROT_SAO`, and classifies success/failure against whether the feature should be supported.

## Dependencies
Uses mmap/unistd/string/stdlib, `<asm/cputable.h>`, and `utils.h`.

## Integration Points
Covers a PowerPC-specific memory-protection flag within the mm generated test set.

## Risks
Feature availability is hardware-specific. Kernel headers and libc must expose the protection flag consistently or compile/runtime behavior can diverge.

## Test/Build Signals
Pass means `PROT_SAO` behavior matches HWCAP expectations; unsupported systems should skip or report expected rejection.
