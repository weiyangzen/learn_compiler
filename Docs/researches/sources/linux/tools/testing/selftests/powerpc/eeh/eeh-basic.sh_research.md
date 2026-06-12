# Research: sources/linux/tools/testing/selftests/powerpc/eeh/eeh-basic.sh

## Purpose
Runs a basic EEH recovery test by injecting EEH errors into eligible PCI devices and checking they recover.

## Important APIs/Data Structures
Sources `eeh-functions.sh`, uses `eeh_test_prep`, `eeh_can_break`, `pe_ok`, and `eeh_one_dev`; tracks temporary `lspci` output, `devices`, and failure counts.

## Control Flow
The script verifies EEH support, snapshots PCI devices, selects breakable function-zero non-VF devices, injects/rechecks each one, diffs final `lspci`, and exits success only if all recover.

## Dependencies
Depends on debugfs EEH injection files, `/sys/bus/pci/devices`, `/proc/powerpc/eeh`, `lspci`, shell tools, and EEH-capable hardware/kernel.

## Integration Points
Primary runnable EEH test from the directory Makefile.

## Risks
It intentionally breaks hardware error states, so device selection is conservative. Recovery can be slow or disruptive on drivers with poor EEH support.

## Test/Build Signals
Exit zero means all selected devices recovered and PCI inventory stayed stable. Exit 4 skips unsupported systems.
