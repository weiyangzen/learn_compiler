# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/sch_tbf_prio.sh

## Purpose
This mlxsw wrapper runs the generic TBF-under-PRIO tests in hardware-only mode. It checks PRIO plus TBF scheduler behavior on offloaded mlxsw ports.

## Important APIs/Data Structures
`sch_tbf_pre_hook` invokes `bail_on_lldpad`, and `TCFLAGS=skip_sw` forces tc to reject software fallback. The implementation is imported from forwarding `sch_tbf_prio.sh`.

## Control Flow
The file only sets the hook and flags before sourcing the shared PRIO TBF test. All runtime control flow is then delegated to the shared scheduler test.

## Dependencies
It depends on the forwarding scheduler library, tc qdisc offload, lldpad detection, and mlxsw hardware support for the tested qdisc hierarchy.

## Integration Points
The wrapper is an mlxsw-specific kselftest entry point. Its integration contract is the hook and `TCFLAGS` variables consumed by the sourced generic script.

## Risks
The file is intentionally thin; any generic-script assumption about software fallback would undermine the mlxsw intent. Active lldpad configuration causes an intentional skip or bail.

## Test/Build Signals
Pass/fail signals are inherited from the generic TBF PRIO script, with `skip_sw` making offload failures visible during qdisc or filter installation.
