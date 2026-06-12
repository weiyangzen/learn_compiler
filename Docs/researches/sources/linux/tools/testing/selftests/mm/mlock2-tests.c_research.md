# Research: sources/linux/tools/testing/selftests/mm/mlock2-tests.c

## Purpose
This file validates `mlock2()` and `mlockall()` lock-on-fault behavior. It checks immediate locking, deferred locking, unlock semantics, present-page behavior, `munlockall()`, and VMA split/merge behavior after partial unlocks.

## Important APIs/data structures
`struct vm_boundaries` records VMA start/end parsed from `/proc/self/maps`. Helpers query `/proc/self/smaps` using `seek_to_smaps_entry()` from `mlock2.h`, inspect `VmFlags: lo`, `Size:`, and `Rss:`, and distinguish fully locked VMAs from lock-on-fault VMAs. Tests use `mlock2_()`, `mlockall()`, `munlock()`, `munlockall()`, `mmap()`, and `munmap()`.

## Control flow
`main()` first probes `mlock2(MLOCK_ONFAULT)` support, then runs a 13-result plan. Individual tests map small anonymous ranges, apply immediate or on-fault locks, inspect VMA flags/RSS, unlock, and verify flags clear. VMA-management tests partially unlock the middle page of a three-page mapping, confirm VMA splitting, then unlock all and confirm merging.

## Dependencies
The file depends on `mlock2.h`, `/proc/self/maps`, `/proc/self/smaps`, kselftest, and kernel support for `mlock2`, `MLOCK_ONFAULT`, and `MCL_ONFAULT`.

## Integration points
It is a standalone mm selftest and shares its syscall/smaps helpers with `mlock-random-test.c`. It validates externally visible VMA state through procfs rather than relying only on syscall return codes.

## Risks
Procfs format changes can affect parsing. Low memlock limits may cause unexpected lock failures depending on runner configuration. `mlockall(MCL_FUTURE)` can affect later mappings inside the same process until `munlockall()`.

## Test/build signals
If `mlock2` is unavailable, the probe exits through `ksft_finished()` without the full plan. Otherwise, the plan has 13 results covering lock, unlock, on-fault, and VMA management paths.
