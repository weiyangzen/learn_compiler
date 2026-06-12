# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/infra/actions.json

## Purpose

`actions.json` verifies that pre-created tc action objects can be referenced from a `matchall` filter by index. Its 19 cases cover a broad action set and one long command echo path.

## Important APIs/Data Structures

Each case is a tc-testing JSON object with setup commands that create ingress state and an action object, a `cmdUnderTest` that attaches `matchall action <kind> index <n>`, and a verification query against the installed filter. Covered actions include `pedit`, `mpls`, `bpf`, `connmark`, `csum`, `ct`, `ctinfo`, `gact`, `gate`, `ife`, `mirred`, `nat`, `police`, `sample`, `skbedit`, `skbmod`, `tunnel_key`, and `vlan`.

## Control Flow

The common flow is to add an ingress qdisc on `$DUMMY`, add one indexed action object, attach that action from a `matchall` filter, then verify the filter exists under `parent ffff:`. All ordinary action-reference cases expect exit `0`. The big-command case uses a large filter command to confirm command echo/logging remains robust while still cleaning up the ingress qdisc.

## Dependencies

The file requires `nsPlugin`, `$TC`, `$DUMMY`, `cls_matchall`, and kernel/iproute2 support for each action kind under test. Some actions have module-specific prerequisites, such as BPF action setup, conntrack-related actions, MPLS/VLAN/tunnel key support, or mirred target devices.

## Integration Points

These cases connect the generic action object store (`tc action add ... index`) with classifier action references (`tc filter ... action ... index`). They also exercise tc-testing setup/teardown sequencing for action objects that are bound through a filter instead of configured inline.

## Risks

Module availability is the main risk: one missing action module can fail a targeted case even if the filter infrastructure is healthy. The verification regex is intentionally broad for many actions, so it confirms binding success more than detailed action serialization. Reference counts and action cleanup need isolation across cases because all tests reuse small index values.

## Test/Build Signals

Signals include valid JSON, 19 collected infrastructure/action tests, all expecting exit `0`, successful filter lookup after indexed action binding, and no leftover ingress qdisc or action references after teardown.
