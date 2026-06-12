# Research: sources/linux/tools/testing/selftests/net/xfrm_policy_add_speed.sh

## Purpose
`xfrm_policy_add_speed.sh` benchmarks and sanity-checks bulk XFRM policy insertion speed. It progressively inserts larger counts of IPv4 block policies and verifies the resulting policy count.

## Important APIs/Data Structures
The script defines `timeout=4m`, `maxpolicies` defaulting to 100000 or 10000 when `KSFT_MACHINE_SLOW=yes`, a temporary batch file, and helpers `cleanup`, `do_dummies4`, and `do_bench`.

## Control Flow
It creates one namespace with `setup_ns ns`. For policy counts 100, 1000, 10000, and up to `maxpolicies`, `do_bench` flushes existing policies, generates an `ip xfrm` batch into the temporary file, runs it with `timeout`, prints elapsed milliseconds, and compares the number of shown `action block` policies to the generated line count.

## Dependencies
Requires root privileges, `ip xfrm`, namespace support, `timeout`, `date +%s%3N`, `wc`, `grep`, and `lib.sh`.

## Integration Points
This is a performance-oriented selftests/net XFRM script. It does not validate forwarding traffic; it validates policy insertion scalability and object count consistency.

## Risks
Runtime can be high at 100000 policies, hence the timeout and `KSFT_MACHINE_SLOW` scaling. Counting `action block` text in `ip xfrm policy show` assumes stable output. The script records warnings and returns nonzero rather than hard-aborting on timeout/count mismatch.

## Test/Build Signals
Each batch prints `Inserted <count> policies in <ms> ms`. Warnings indicate timeout or count mismatch. Exit status is `ret`.
