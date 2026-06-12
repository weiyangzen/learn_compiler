# Research: sources/linux/tools/testing/selftests/net/packetdrill/defaults.sh

## Purpose
This shell helper normalizes TCP-related sysctl and qdisc settings before packetdrill scripts run, giving tests deterministic production TCP behavior.

## Important APIs/Data Structures
It is a sequence of `sysctl -q` assignments and one `tc qdisc add` for `tun0`. Settings cover metrics flush, TCP buffers, timestamps, SYN retries, F-RTO, SACK/DSACK/FACK, reordering, CUBIC, RACK/TLP, TSO sizing, ECN, pacing ratios, notsent low-water mark, Fast Open, Fast Open key, and syncookies.

## Control Flow
The script executes top to bottom and intentionally suppresses most command output. It first clears cached TCP metrics, then applies sysctls, and finally replaces the default qdisc on `tun0` with `pfifo` to avoid pacing-sensitive packetdrill failures.

## Dependencies
It depends on shell, `ip`, `sysctl`, `tc`, a network namespace where `tun0` exists, and permission to modify TCP sysctls.

## Integration Points
Packetdrill scripts source or invoke this helper to get a known TCP baseline before checking packet timing and state transitions.

## Risks
The settings mutate namespace sysctls and assume names exist on the running kernel. The final `tc` command can fail if `tun0` has not been created yet or already has an incompatible qdisc.

## Test/Build Signals
The primary signal is packetdrill timing stability. Direct command output is quiet, so failures generally appear as packetdrill script failures rather than verbose setup logs.
