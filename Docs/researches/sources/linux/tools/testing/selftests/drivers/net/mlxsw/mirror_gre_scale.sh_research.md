# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/mirror_gre_scale.sh

## Purpose
Helper library for scale testing many mirror-to-ip6gretap offloads on mlxsw.

## Important APIs and Data Structures
Exports `MIRROR_NUM_NETIFS=6`, address formatter `mirror_gre_ipv6_addr`, batch creation/destruction helpers, `mirror_gre_test`, `mirror_gre_setup_prepare`, and `mirror_gre_cleanup`. It creates one tunnel and tc flower mirror rule per requested count.

## Control Flow
Including harnesses call setup, then `mirror_gre_test count should_fail`. The helper assigns per-index host and underlay IPv6 addresses, creates `gt6-N` and `h3-gt6-N`, batches tc mirror filters, optionally verifies failure, and sends per-destination traffic to confirm each tunnel receives mirrored packets.

## Dependencies
Sources `../../../../net/forwarding/mirror_lib.sh` and expects the including script to provide generic forwarding helpers, `NETIFS`, `tc`, `tunnel_create`, and capture helpers.

## Integration Points
Provides reusable mlxsw resource-scale coverage for GRE mirror offload limits without being a standalone `ALL_TESTS` script.

## Risks
Batch files and many tunnel devices can leave residue if cleanup is skipped. Address generation must avoid overlaps with other tests. Offload count failures are reported through `check_err_fail`, so callers must pass accurate `should_fail` expectations.

## Test/Build Signals
Signals are successful tc batch insertion, mirror packet capture per tunnel, or expected insertion failure. It is included by scale harnesses rather than run directly.
