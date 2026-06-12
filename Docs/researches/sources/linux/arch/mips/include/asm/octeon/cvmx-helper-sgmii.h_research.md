# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-helper-sgmii.h

## Purpose
Declares the SGMII-specific helper interface for probing, enumerating, enabling, and managing link state on serial Gigabit MAC lanes.

## Important APIs/Data Structures
- `__cvmx_helper_sgmii_probe(int interface)` and `__cvmx_helper_sgmii_enumerate(int interface)` split discovery from pure port counting.
- `__cvmx_helper_sgmii_enable(int interface)` performs the actual medium-specific bring-up.
- `__cvmx_helper_sgmii_link_get` and `__cvmx_helper_sgmii_link_set` exchange `union cvmx_helper_link_info` between PHY/PCS state and MAC configuration.

## Control Flow
The intended sequence is explicit in the comments: probe while the interface is still down, enumerate how many ports are attached, then enable the interface after IPD is up but before PKO is active. Link management is a separate steady-state control path that polls or learns negotiated state and reapplies the same speed/duplex information to Octeon’s packet output side.

## Dependencies
- Shares the generic helper link-state type defined in `cvmx-helper.h`.
- Implicitly depends on QLM/PCS logic and any needed errata workarounds, though those dependencies are intentionally abstracted away from this header.
- Requires an implementation that understands which interfaces map to SGMII hardware.

## Integration Points
- Included by `cvmx-helper.h` and dispatched from the central helper routines based on detected interface mode.
- Sits between generic packet-I/O initialization and lower-level SerDes/PHY code.

## Risks
- SGMII is sensitive to serial link training and PHY/PCS agreement, so a clean helper prototype surface can still hide fragile implementation requirements.
- The separation between probe and enumerate suggests some platforms may distinguish link hardware discovery from logical port count; collapsing those concepts in callers would be unsafe.

## Test/Build Signals
- Build-time confidence comes from callers matching the declarations.
- Runtime checks are serial link bring-up success, correct port exposure, and accurate propagation of negotiated speed and duplex into the MAC path.
