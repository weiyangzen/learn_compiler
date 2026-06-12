# Research: sources/linux/drivers/soundwire/amd_manager.h

## Purpose
This header defines AMD ACP SoundWire register offsets, bit masks, revision-specific port limits, interrupt masks, and data-port register maps used by `amd_manager.c`.

## Important APIs and Data Structures
- ACP global and SoundWire-manager register offsets cover pad control, interrupts, enable/reset, immediate commands, state changes, clock control, audio TX/RX ports, and wake/device state.
- Bit masks describe immediate command/response fields, slave status packing, data-port frame format fields, wake events, host wake interrupts, and power/device state.
- `struct sdw_manager_dp_reg` groups the five registers needed to program one manager data port.
- `acp63_sdw0_dp_reg`, `acp63_sdw1_dp_reg`, and `acp70_sdw_dp_reg` map logical DAI/port IDs to ACP register offsets.
- `sdw_manager_reg_mask_array` maps manager instances to external interrupt-control masks.

## Control Flow
The header does not execute logic directly. Runtime code selects a register-map array according to ACP revision and manager instance, then uses each `sdw_manager_dp_reg` entry for port parameter, transport parameter, and channel-enable programming.

## Dependencies
The header includes `<linux/soundwire/sdw_amd.h>` for AMD SoundWire constants such as manager count and ACP revision IDs. It assumes Linux bitfield macros such as `BIT()`, `GENMASK()`, and `GENMASK_ULL()` are available through consumers.

## Integration Points
The maps define the contract between ASoC DAI IDs, SoundWire logical ports, AMD ACP hardware registers, and the DMA driver's expected port mapping. Comments explicitly document SDW0 and SDW1 CPU DAI to manager-port relationships.

## Risks
- The register-map arrays are `static` in a header, so each translation unit including the header gets its own copy. In this subset it is primarily consumed by `amd_manager.c`, but broader inclusion would duplicate data.
- Port mapping is hardware-revision-specific; using the wrong map can program TX/RX registers for the wrong DAI.
- Many masks are raw constants, so accidental use of unshifted values with `amd_updatel()` or `u32p_replace_bits()` could corrupt fields.
- ACP revision coverage must be updated whenever new hardware revisions change port topology.

## Test and Build Signals
- Compile coverage of this header is primarily through `amd_manager.c`.
- Register programming tests should compare expected offsets for ACP63 SDW0, ACP63 SDW1, and ACP70+.
- Audio routing validation should confirm that DMA channel selection matches the documented DAI-to-port mapping.
