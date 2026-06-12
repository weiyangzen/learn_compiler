# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-helper-rgmii.h

## Purpose
Declares RGMII/GMII/MII-specific helper hooks for interface discovery, activation, loopback, and link management on Octeon packet ports.

## Important APIs/Data Structures
- `__cvmx_helper_rgmii_probe(int interface)` discovers how many MAC ports exist on an interface.
- `__cvmx_helper_rgmii_enumerate` aliases directly to the probe routine.
- `cvmx_helper_rgmii_internal_loopback(int port)` exposes a dedicated local test mode for a selected IPD port.
- `__cvmx_helper_rgmii_enable`, `__cvmx_helper_rgmii_link_get`, and `__cvmx_helper_rgmii_link_set` are the main operational hooks, all centered around `union cvmx_helper_link_info`.

## Control Flow
The helper framework probes an interface first, using the result as both discovery and enumeration. After IPD is enabled, the enable routine is expected to program ASX, GMX, and PKO-related state for RGMII operation. Link state then flows through a get/set pair: query autonegotiated state from PHY-facing code and apply the matching MAC-side configuration. The internal loopback helper is an alternate control path used for validation or diagnostics.

## Dependencies
- Depends on `union cvmx_helper_link_info`, which is defined in the generic helper header.
- The comments tie enable sequencing to ASX, GMX, and PKO, so the implementation is coupled to those hardware blocks even though they are not included here.
- Link handling also depends on board-specific PHY address and status helpers outside this header.

## Integration Points
- This header is one of the central mode-specific branches included from `cvmx-helper.h`.
- It bridges generic helper dispatch with board PHY logic and GMX register programming.
- The loopback entry point integrates with board diagnostics or test traffic generators.

## Risks
- The get/set contract requires callers to keep MAC configuration synchronized with autonegotiated PHY state; mismatches can leave the link up electrically but unusable logically.
- The probe alias means enumeration cannot diverge from discovery behavior without changing callers.
- Internal loopback can mask external wiring or PHY issues if used carelessly during debugging.

## Test/Build Signals
- Build coverage comes from helper-layer consumers compiling against the prototypes.
- Runtime signals include correct port count, successful RGMII bring-up, accurate link speed/duplex reporting, and working internal loopback behavior.
