# Research: sources/linux/drivers/net/ethernet/intel/igc/igc_phy.h

## Purpose
`igc_phy.h` declares the IGC copper PHY helper interface used by the rest of the driver. It exposes reset, identification, link polling, link setup, PHY power management, GPY register access, downshift status update, and PHY firmware-version retrieval.

## Important APIs/data structures
- Reset and identification declarations: `igc_check_reset_block()`, `igc_phy_hw_reset()`, and `igc_get_phy_id()`.
- Link declarations: `igc_phy_has_link()`, `igc_check_downshift()`, and `igc_setup_copper_link()`.
- Power declarations: `igc_power_up_phy_copper()` and `igc_power_down_phy_copper()`.
- GPY register declarations: `igc_write_phy_reg_gpy()` and `igc_read_phy_reg_gpy()`.
- Firmware declaration: `igc_read_phy_fw_version()`.
- The header includes `igc_mac.h`, which supplies `struct igc_hw`, integer aliases, MAC/PHY constants, and related declarations needed by these prototypes.

## Control flow
The header has no runtime control flow. Its include guard `_IGC_PHY_H_` prevents repeated declarations, and its function prototypes define the callable PHY surface that MAC, probe, watchdog, and hardware-invariant code can bind into operation tables or call directly.

## Dependencies
`igc_phy.h` directly depends on `igc_mac.h`. Through that include, users receive the hardware structure and basic type definitions required by the prototypes. The declared functions depend at link time on `igc_phy.c` providing the implementations.

## Integration points
- Hardware invariant setup can assign `igc_read_phy_reg_gpy()` and `igc_write_phy_reg_gpy()` to PHY operation tables and use the reset/link helpers as MAC-layer operations.
- Main driver code uses the power and link helpers during open, reset, close, suspend, resume, and watchdog link state transitions.
- PHY diagnostics and ethtool-facing code can include this header to read ID, link state, downshift state, or firmware version without knowing the MDIC/XMDIO details.
- `igc_phy.c` includes this header so exported implementation signatures stay aligned with the declarations.

## Risks
- Because this header includes `igc_mac.h`, changes to MAC header dependencies can affect all PHY includers and increase rebuild coupling.
- Public prototypes expose low-level register access; callers must pass encoded GPY offsets correctly and handle negative IGC error returns.
- The header does not document locking requirements. For register access, the implementation acquires semaphores only for the MDIC path, while callers still need to consider broader device reset/remove synchronization.
- Prototype drift would break operation-table assignment or direct calls; this header is the contract that prevents silent mismatches.

## Test/build signals
- Build signals include successful compilation of all includers, no duplicate declaration conflicts, and successful linking against `igc_phy.c`.
- Operation-table tests should verify that functions declared here can be assigned to the expected callback signatures.
- Runtime signals are produced by users of the header: PHY reset completion, ID readout, copper link setup, power transitions, GPY register access, and firmware-version reporting.
