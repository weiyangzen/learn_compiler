# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_hpo_fixed_vs_pe_retimer_dp.h

## Purpose
Declares the HPO fixed VS/PE retimer HWSS selection API.

## Important APIs/Data Structures
- Declares `requires_fixed_vs_pe_retimer_hpo_link_hwss()` and `get_hpo_fixed_vs_pe_retimer_dp_link_hwss()`.
- Includes `link_service.h` for link and HWSS declarations.

## Control Flow
- No runtime control flow. The predicate is used by selection code, and the getter returns the static HPO retimer vtable from the implementation.

## Dependencies
- Implemented by `link_hwss_hpo_fixed_vs_pe_retimer_dp.c`.
- Depends on the same fixed retimer chip capability semantics as the DIO retimer path.

## Integration Points
- Allows HWSS selection to route DP2/HPO links with fixed retimers into specialized test-pattern and FFE behavior.
- Exposes the vtable to DPMS/link programming without exposing internal vendor sequence helpers.

## Risks
- A capability predicate mismatch between DIO and HPO retimer paths would select inconsistent behavior for the same board class.
- The header does not encode that the returned HWSS requires HPO link resources.

## Test/Build Signals
- Build success verifies declarations against implementation.
- Functional coverage should include fixed retimer HPO link selection and DP2 test-pattern flows.
