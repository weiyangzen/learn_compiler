# Research: sources/linux/tools/testing/selftests/powerpc/eeh/eeh-vf-aware.sh

## Purpose
Tests EEH recovery for SR-IOV virtual functions whose drivers support EEH recovery callbacks.

## Important APIs/Data Structures
Sources `eeh-functions.sh`, uses `eeh_test_prep`, `eeh_enable_vfs`, `eeh_can_recover`, `eeh_one_dev`, and `eeh_disable_vfs` while tracking tested/passed counters.

## Control Flow
The script enables one VF per suitable PF, skips VFs without recovery-aware drivers, injects EEH errors into the rest, disables VFs, and exits according to recovery results.

## Dependencies
Depends on SR-IOV-capable PCI devices, EEH debugfs, PCI sysfs `sriov_numvfs`, and helper functions.

## Integration Points
Complements the basic EEH test with VF-specific coverage for recovery-aware drivers.

## Risks
The final test expression references `failed` despite tracking `tested`/`passed`, which risks incorrect exit behavior. VF enable/disable failures can affect hardware state.

## Test/Build Signals
Skip code 4 means no usable VFs or unsupported EEH. A correct pass should require all tested recovery-aware VFs to recover.
