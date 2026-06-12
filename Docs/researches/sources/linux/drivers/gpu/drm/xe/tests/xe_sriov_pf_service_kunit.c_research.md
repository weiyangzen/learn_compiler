# Research: sources/linux/drivers/gpu/drm/xe/tests/xe_sriov_pf_service_kunit.c

## Purpose
This KUnit file validates PF-side SR-IOV service version negotiation behavior for base and latest service version ranges.

## Important APIs/Data Structures
It uses `pf_service_test_init()` and negotiation tests such as `pf_negotiate_any()`, `pf_negotiate_base_match()`, `pf_negotiate_base_newer()`, `pf_negotiate_base_next()`, `pf_negotiate_base_older()`, `pf_negotiate_latest_match()`, and related previous/next cases.

## Control Flow
Initialization prepares PF service state. Each test constructs a requested service version range, invokes negotiation, and asserts accepted version or failure depending on whether the request overlaps supported base/latest ranges.

## Dependencies
It depends on KUnit, Xe KUnit fake-device helpers, and SR-IOV PF service negotiation APIs/data.

## Integration Points
The suite protects PF/VF compatibility negotiation before SR-IOV services are used.

## Risks
Boundary handling is critical: accepting too-new or too-old versions can break PF/VF protocol compatibility, while rejecting adjacent supported versions can prevent valid VF operation.

## Test/Build Signals
Suite name is `pf_service`. Passing signals include correct accept/reject results for any, exact, newer, next, older, and previous version scenarios.
