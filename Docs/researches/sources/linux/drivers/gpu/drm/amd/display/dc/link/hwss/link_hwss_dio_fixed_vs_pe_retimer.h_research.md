# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_dio_fixed_vs_pe_retimer.h

## Purpose
Declares the DIO fixed VS/PE retimer helper API and HWSS getter. It is the shared contract for selecting and reusing fixed retimer behavior from DIO and HPO retimer implementations.

## Important APIs/Data Structures
- Declares lane config conversion, manual automation exit, four-lane output programming, retimer requirement predicate, and vtable getter.
- Includes `link_service.h`, which provides the link and HWSS type universe used by the declarations.

## Control Flow
- The header has no runtime control flow. Its exported functions are called during HWSS selection, DP link output enable, and retimer test-pattern handling.

## Dependencies
- Requires `struct dc_link` and `struct link_hwss` declarations from link service headers.
- Implemented by `link_hwss_dio_fixed_vs_pe_retimer.c`; consumed by `link_hwss_hpo_fixed_vs_pe_retimer_dp.c`.

## Integration Points
- Lets HPO retimer code share DIO retimer detection and fixed vendor programming helpers instead of duplicating those entry points.
- The requirement predicate gates HWSS selection for boards advertising `DP_FIXED_VS_EN`.

## Risks
- Hardware-specific helpers are exposed without encoding their preconditions in types; callers must know when fixed retimer sequences are valid.
- Future USB-C orientation support will need API or implementation changes if lane mapping becomes more complex.

## Test/Build Signals
- A successful build confirms declarations match DIO and HPO retimer users.
- Hardware validation should cover both DIO and HPO fixed retimer paths because this header spans both.
