# Research: sources/linux/tools/testing/selftests/powerpc/eeh/eeh-vf-unaware.sh

## Purpose
Tests EEH behavior for SR-IOV virtual functions after unbinding drivers that report EEH recovery support, simulating unaware VFs.

## Important APIs/Data Structures
Sources `eeh-functions.sh`, uses VF enable/disable helpers, `eeh_can_recover`, and `eeh_one_dev`; tracks `failed` count.

## Control Flow
The script enables VFs, unbinds recovery-aware drivers, injects EEH errors into each VF, counts failed recoveries, disables VFs, and exits based on failure count.

## Dependencies
Depends on EEH debugfs, SR-IOV sysfs, PCI driver unbind files, and shell helpers.

## Integration Points
Provides VF-unaware recovery coverage alongside the VF-aware script and basic PF/device test.

## Risks
Driver unbinds can disrupt devices and are not rebound here. The final `test "$failed" != 0` appears inverted for conventional pass-on-zero-fail semantics.

## Test/Build Signals
Skip code 4 covers unsupported/no-VF cases. Runtime logs show each VF break and recovery outcome.
