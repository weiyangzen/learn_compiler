# Research: sources/linux/tools/testing/selftests/lkdtm/stack-entropy.sh

## Purpose
This script estimates kernel stack randomization entropy by repeatedly triggering LKDTM's `REPORT_STACK` action and counting distinct reported stack offsets in dmesg.

## Important APIs/Data Structures
It uses `/sys/kernel/debug/provoke-crash/DIRECT` as the LKDTM trigger, kselftest skip code `4`, a temporary dmesg-follow log, a sample count argument defaulting to `1000`, and a calculated `bits` value based on unique observed offsets.

## Control Flow
After checking LKDTM availability, the script starts `dmesg --follow` in the background, writes `REPORT_STACK` to the trigger for each sample, optionally reports terminal progress, kills the dmesg follower, extracts the most recent sample window with `tac` and `grep`, counts unique offsets, converts the count to a binary-width estimate with `bc`, and fails if the result is below five bits.

## Dependencies
The script requires LKDTM/debugfs, dmesg read access, `bc`, `tac`, `awk`, `sort`, `uniq`, `wc`, and permission to write the trigger file.

## Integration Points
It is listed as `TEST_PROGS` in the LKDTM Makefile, separate from generated `tests.txt` wrappers. It validates boot/runtime stack randomization behavior, especially `randomize_kstack_offset`.

## Risks
The entropy estimate is sampling-based and can vary with sample count, dmesg truncation, or log access policy. If dmesg output format changes, the grep/awk extraction may undercount. Killing the dmesg follower without waiting can race with final log writes.

## Test/Build Signals
Pass prints `Bits of stack entropy: N` with `N >= 5`. It skips if LKDTM is unavailable and fails with a low-entropy message when insufficient offset diversity is observed.
