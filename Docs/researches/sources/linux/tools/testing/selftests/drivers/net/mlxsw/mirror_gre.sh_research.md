# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/mirror_gre.sh

## Purpose
Tests mlxsw-specific rejection and offload behavior for GRE/IP6GRE mirror sessions using the standard forwarding GRE mirror topology.

## Important APIs and Data Structures
Defines setup for keyful ip6gretap and soft-underlay tunnels plus tests `test_keyful`, `test_soft`, `test_tos_fixed`, and `test_ttl_inherit`. It uses mirror helpers `mirror_install`, `mirror_uninstall`, `quick_test_span_gre_dir`, and `fail_test_span_gre_dir`.

## Control Flow
Setup creates the common mirror topology, underlay addresses, a keyful tunnel pair, and a soft veth underlay tunnel pair. Tests install matchall mirrors to unsupported or temporarily modified tunnels and expect offload failure, then restore supported settings and run quick GRE mirror validation.

## Dependencies
Sources `lib.sh`, `mirror_lib.sh`, `mirror_gre_lib.sh`, and `mirror_gre_topo_lib.sh`. Depends on gretap/ip6gretap tunnel APIs, matchall tc actions, VRFs, and mirror test helpers.

## Integration Points
Integrates mlxsw SPAN-to-GRE offload constraints with generic tunnel mirror selftests.

## Risks
The test intentionally flips tunnel TTL/TOS and relies on offload failure detection. Soft-underlay veth state and keyful tunnel cleanup must be isolated. Hardware capabilities vary by Spectrum generation.

## Test/Build Signals
Pass is expected failure for unsupported keyful/soft/fixed-TOS/TTL-inherit cases and successful quick checks after restoring supported settings. Requires six interfaces.
