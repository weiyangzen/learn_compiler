# Research: sources/linux/include/linux/pcs-rzn1-miic.h

## Purpose
Declares the RZN1 MIIC PCS factory interface for Ethernet drivers using phylink with a device-tree described MIIC block.

## Important APIs/Data Structures
`miic_create(struct device *dev, struct device_node *np)` creates and returns an opaque `struct phylink_pcs`. `miic_destroy(struct phylink_pcs *pcs)` releases it. The header forward-declares `struct phylink` and `struct device_node`, though the public prototypes use `struct phylink_pcs`, `struct device`, and `struct device_node`.

## Control Flow
A platform or MAC driver calls `miic_create` with its device and the relevant device-tree node. The implementation allocates/configures the MIIC-backed PCS and returns it to the caller for phylink integration. On removal or probe-error unwind, the caller invokes `miic_destroy`.

## Dependencies
The header relies on external declarations for `struct device`, `struct device_node`, and `struct phylink_pcs` from surrounding include context; it does not include `device.h` or `phylink.h` itself. It is therefore lightweight but assumes consumers already include the needed type definitions or tolerate incomplete struct pointers.

## Integration Points
This interface sits between Renesas RZN1 MIIC hardware support, device tree, Ethernet MAC drivers, and phylink. It provides the PCS object that phylink uses for link setup and status handling.

## Risks
The sparse includes mean standalone inclusion may expose missing forward declarations depending on compiler context. The `struct phylink` forward declaration appears unused by this header, while `struct phylink_pcs` is not forward-declared here. Runtime risks are invalid device-tree nodes, mismatched lifetime management, and probe-error paths that forget `miic_destroy`.

## Test/Build Signals
Build tests should include this header from its intended driver context and from a minimal translation unit to catch declaration assumptions. Runtime signals include successful device-tree lookup, MIIC PCS creation, phylink operation, and clean destruction on normal remove and failed probe paths.
