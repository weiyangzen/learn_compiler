# Research: sources/linux/tools/testing/selftests/tc-testing/scripts/taprio_wait_for_admin.sh

## Purpose
`taprio_wait_for_admin.sh` is a shell helper that waits for a taprio administrative schedule update to be applied. It loops until the root qdisc JSON no longer reports an `admin` options block.

## Important APIs/Data Structures
The script takes two positional arguments: the tc binary path/name and the device name. It runs `$TC -j qdisc show dev $ETH root` and pipes the JSON to `jq '.[].options | has("admin")'`.

## Control Flow
It shifts off `TC` and `ETH`, then loops forever. Each iteration checks whether the qdisc options still have `admin`; when the value is `false`, the loop breaks and the script exits successfully. Otherwise it sleeps one second and polls again.

## Dependencies
It depends on bash, iproute2 `tc` JSON output, `jq`, kernel taprio support, and a test interface configured by the calling case.

## Integration Points
The helper is installed with the tc-testing `scripts` directory and can be referenced by JSON setup or verify commands for taprio tests that need to wait for hrtimer-applied schedule changes.

## Risks
There is no timeout, so a stuck `admin` state can hang the invoking test indefinitely. It also assumes `jq` is installed and that tc JSON shape keeps `options.admin` semantics.

## Test/Build Signals
Exit status is the signal consumed by tdc: normal completion means the `admin` block disappeared; command or parsing failures can still disrupt the caller.
