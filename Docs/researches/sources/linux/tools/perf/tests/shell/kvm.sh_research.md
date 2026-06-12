# Research: sources/linux/tools/perf/tests/shell/kvm.sh

## Purpose
Tests `perf kvm` stat, record/report, buildid-list, and live stat modes using a temporary QEMU KVM process.

## Important APIs/Data Structures
Uses qemu-system binary selection by architecture, `/dev/kvm`, pidfile, `perf kvm stat record/report/live`, `perf kvm --host record`, `perf kvm report`, and `perf kvm buildid-list`.

## Control Flow
`setup_qemu` checks qemu, KVM device access, and KVM event record permissions, then starts a daemonized VM process. Tests record VM exits, report `VM-EXIT`, profile host-side data, report event count, list build IDs, and run live stats under timeout.

## Dependencies
Requires QEMU, accessible `/dev/kvm`, KVM PMU/trace permissions, and timeout utility.

## Integration Points
Broad smoke coverage for perf kvm subcommands against a live KVM process.

## Risks
Starting qemu without a kernel may behave differently across qemu versions. Permissions are a common skip source.

## Test/Build Signals
Setup skips exit 2. Subtest failures set `err=1`; cleanup kills qemu.
