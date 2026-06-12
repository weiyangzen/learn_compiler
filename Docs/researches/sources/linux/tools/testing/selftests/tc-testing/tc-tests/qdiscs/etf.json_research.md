# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/qdiscs/etf.json

## Purpose

This file defines 5 tests for the Earliest TxTime First qdisc, `etf`. It validates creation with the required clock ID, delta configuration, deadline mode, socket-check bypass, and deletion.

## Important APIs/Data Structures

The JSON array follows the standard tc-testing schema. All entries are category `qdisc/etf` and require `nsPlugin`. Commands use `tc qdisc add|del ... etf` on `$DUMMY`, with `clockid CLOCK_TAI` required for add commands and optional `delta`, `deadline_mode`, and `skip_sock_check`.

## Control Flow

Creation tests add ETF as a root qdisc, verify the displayed settings, and remove it. The deletion test creates the qdisc in setup and then runs `tc qdisc del`. All cases expect exit code `0`.

## Dependencies

The tests require `tc`, `$DUMMY`, namespace setup, kernel ETF support, and clock ID parsing for `CLOCK_TAI`. Some runtime environments may require ETF kernel configuration not present in generic builds.

## Integration Points

The file validates iproute2 ETF syntax against kernel qdisc creation. It also touches time-aware networking configuration because ETF relies on transmit timestamps and clock selection.

## Risks

ETF support is configuration-sensitive and may be absent. The add cases verify syntax and qdisc state, not actual scheduled packet transmission. Output formatting for `clockid` or `delta` can change across iproute2 versions.

## Test/Build Signals

Passing results confirm ETF can be installed, configured, shown, and deleted. Failures indicate missing `sch_etf`, rejected time-aware options, or changed display serialization.
