# Research: sources/linux/arch/s390/boot/als.c

## Purpose
This file checks early in s390 boot whether the running machine provides all architecturally required facilities and prints a readable failure message if not.

## Important APIs/Data Structures
The static `als[]` array is initialized from `FACILITIES_ALS` and describes the facility bits the kernel requires. Key functions are `u16_to_decimal()`, `print_missing_facilities()`, `facility_mismatch()`, and `verify_facilities()`.

## Control Flow
`verify_facilities()` reads the facility list with `__stfle()` and compares it against `als[]`. If any required bits are missing, it calls `facility_mismatch()`, which fetches the CPU ID, prints a fatal explanation and the machine type, emits a comma-separated list of missing facility numbers through `print_missing_facilities()`, and then enters `disabled_wait()`. `print_missing_facilities()` computes the missing bit numbers, keeps output within line-length bounds, and sends the result through `boot_emerg()`.

## Dependencies
It depends on early boot console output, CPU/facility query helpers, lowcore/facility definitions, and `boot.h`.

## Integration Points
This file is part of the s390 early boot validation path, ensuring the kernel built for a selected architecture level does not proceed on hardware lacking required facilities.

## Risks
The behavior is intentionally fatal on mismatch. The main correctness risk is keeping `FACILITIES_ALS` aligned with the actual minimum hardware requirements implied by the selected architecture level and enabled features.

## Test/Build Signals
Successful boot on supported hardware is the normal signal. On unsupported systems the expected signal is an emergency console message naming the missing facility bits before the CPU enters a disabled wait state.
