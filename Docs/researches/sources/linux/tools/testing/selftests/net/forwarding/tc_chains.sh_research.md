# Research: sources/linux/tools/testing/selftests/net/forwarding/tc_chains.sh

## Purpose
This selftest validates tc filter chains, chain creation/destruction, `goto chain` behavior, and template filter constraints. It checks both software and optional offloaded paths.

## Important APIs/Data Structures
`ALL_TESTS` covers `unreachable_chain_test`, `gact_goto_chain_test`, `create_destroy_chain`, and `template_filter_fits`. It uses two netifs, clsact on H2, flower filters with explicit chain IDs, and `tcflags="skip_hw"` initially.

## Control Flow
Setup creates H1/H2 and clsact on H2. The unreachable-chain test verifies that a filter in a non-referenced chain is not hit. The goto test adds a default-chain rule that jumps to chain 1 and checks counters. Chain management tests create/show/delete chains, and template tests verify match-key constraints. Offload-capable environments rerun with `skip_sw`.

## Dependencies
It sources `tc_common.sh` and `lib.sh`, and depends on `tc chain`, flower, gact, mausezahn, and counter polling helpers.

## Integration Points
The file integrates tc chain control plane operations with actual classifier traversal in the ingress datapath. It also checks template enforcement, which ties tc filter schema constraints to insertion behavior.

## Risks
Output parsing for chain show/dump can be iproute2-version-sensitive. Offload support for chains and templates may vary. Chain cleanup must remove filters in the right order to avoid busy-chain errors.

## Test/Build Signals
Signals include tc command success/failure checks, packet counter assertions, and `log_test` results. There is no compilation step.
