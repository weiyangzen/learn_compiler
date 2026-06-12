# Research: sources/linux/tools/testing/selftests/x86/bugs/its_permutations.py

## Purpose
This Python script boots a matrix of kernel command-line mitigation settings under virtme-ng and validates ITS sysfs status for each permutation.

## Important APIs/Data Structures
It defines `input_options` for `indirect_target_selection`, `retbleed`, and `spectre_v2`, default kernel parameters, a `BOOT_CMD` using `vng --run`, and a `pretty_print()` colorizer for TAP/log output.

## Control Flow
The script skips if ITS is not applicable or `vng` is missing. It computes all parameter combinations, sets the kselftest plan to that count, boots the current x86 kernel image once per combination with appended params, runs `its_sysfs.py` inside the guest, records pass/fail from the subprocess return code, prints logs, and writes aggregate output to `logs.txt`.

## Dependencies
It requires virtme-ng, an available `arch/x86/boot/bzImage`, Python, and the companion `its_sysfs.py` script. It also depends on enough host resources to boot many VM permutations.

## Integration Points
This script is part of the x86 bugs kselftest group and delegates the actual mitigation-status policy check to `its_sysfs.py`.

## Risks
VM boot failures, missing kernel image, or host virtualization issues can look like mitigation failures. `shell=True` command construction relies on controlled local parameter strings.

## Test/Build Signals
Each permutation emits one kselftest result. Colored logs show nested TAP output, and `logs.txt` preserves the combined guest output for later inspection.
