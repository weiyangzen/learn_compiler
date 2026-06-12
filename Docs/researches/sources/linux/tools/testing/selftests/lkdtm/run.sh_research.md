# Research: sources/linux/tools/testing/selftests/lkdtm/run.sh

## Purpose
This script is the generic LKDTM kselftest runner. A generated copy is named after a specific LKDTM trigger, and the script uses that basename to provoke the kernel test and validate new dmesg output against `tests.txt` expectations.

## Important APIs/Data Structures
Key paths are `/sys/kernel/debug/provoke-crash/DIRECT` and `/sys/kernel/debug/clear_warn_once`. The script uses the kselftest skip code `4`, temporary files for baseline/current dmesg, and `tests.txt` lines containing trigger names plus expected regexes or skip rationale.

## Control Flow
The script verifies LKDTM availability, derives `test` from `basename $0 .sh`, finds its `tests.txt` line, checks the trigger appears in the LKDTM debugfs trigger file, extracts the expected regex, handles commented-out tests as skips, optionally parses `repeat:N`, clears WARN_ONCE state, snapshots dmesg, writes the trigger via `cat`, diffs new dmesg content with `comm`, then greps for expected success or XFAIL text.

## Dependencies
It depends on debugfs, LKDTM built-in or loadable via `/sbin/modprobe`, dmesg access, GNU-ish `grep`, `cut`, `mktemp`, `comm`, and `seq`.

## Integration Points
The LKDTM Makefile installs this script under many generated names. `tests.txt` is the authoritative matrix, and kernel LKDTM debugfs support is the runtime backend.

## Risks
Dmesg access may be restricted by kernel policy, causing false failures. Expected-output regexes can be brittle across kernel log wording changes. Some LKDTM triggers intentionally crash or hang, so commented entries must remain respected.

## Test/Build Signals
Skip messages indicate missing LKDTM, missing trigger support, or a commented test. Pass requires the expected regex in new dmesg. Failure prints the captured log and `missing '<expect>': [FAIL]`.
