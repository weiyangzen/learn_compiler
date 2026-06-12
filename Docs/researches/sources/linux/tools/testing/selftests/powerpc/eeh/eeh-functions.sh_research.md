# Research: sources/linux/tools/testing/selftests/powerpc/eeh/eeh-functions.sh

## Purpose
Shared shell library for PowerPC EEH tests, handling support checks, PE state validation, error injection, VF setup, and cleanup.

## Important APIs/Data Structures
Defines `log`, `pe_ok`, `eeh_supported`, `eeh_test_prep`, `eeh_can_break`, `eeh_one_dev`, `eeh_has_driver`, `eeh_can_recover`, `eeh_find_all_pfs`, `eeh_enable_vfs`, and `eeh_disable_vfs`.

## Control Flow
Helpers inspect `/proc` and sysfs, configure debugfs EEH knobs, filter unsafe devices, inject break/check operations, poll recovery up to `EEH_MAX_WAIT`, and manage SR-IOV VFs for VF-specific tests.

## Dependencies
Depends on PowerPC EEH debugfs files, PCI sysfs, optional pseries device-tree properties, `realpath`, `basename`, `seq`, and shell arithmetic.

## Integration Points
Sourced by all EEH shell tests to centralize environment gating and device manipulation.

## Risks
Device error injection is inherently disruptive. Comments note drivers and bridges that should be skipped. A bug in VF cleanup can leave SR-IOV enabled after tests.

## Test/Build Signals
Skip exit code 4 indicates unsupported/misconfigured EEH. Helper success/failure determines the final status of calling scripts.
