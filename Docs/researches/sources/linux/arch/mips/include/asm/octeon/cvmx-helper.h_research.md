# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-helper.h

## Purpose
Provides the top-level public helper interface for Octeon packet I/O. It defines the normalized interface-mode and link-state types, includes the media-specific helper headers, and declares the generic orchestration entry points for packet-I/O initialization and per-interface management.

## Important APIs/Data Structures
- `cvmx_helper_interface_mode_t` enumerates the supported interface types: disabled, RGMII/GMII, SPI, PCIE, XAUI, SGMII, PICMG, NPI, and LOOP.
- `union cvmx_helper_link_info` is the common link contract with `link_up`, `full_duplex`, and `speed` fields packed into a `uint64_t`.
- Global helper entry points include `cvmx_helper_ipd_and_packet_input_enable`, `cvmx_helper_initialize_packet_io_global`, `cvmx_helper_ports_on_interface`, `cvmx_helper_get_number_of_interfaces`, `cvmx_helper_interface_get_mode`, `cvmx_helper_link_get`, `cvmx_helper_link_set`, `cvmx_helper_interface_probe`, and `cvmx_helper_interface_enumerate`.
- The header also directly includes the mode-specific helper headers, making it the aggregate API surface for packet media support.

## Control Flow
The declarations imply a layered control sequence. System bring-up starts with global packet-I/O initialization, then per-interface probing and enumeration determine which media-specific helper path applies. `cvmx_helper_interface_get_mode` selects the dispatch branch, and steady-state management uses the common `link_get` / `link_set` interface regardless of the underlying medium. Finally, `cvmx_helper_ipd_and_packet_input_enable` is the transition from configured state to active packet reception.

## Dependencies
- Includes `cvmx-config.h`, `cvmx-fpa.h`, and `cvmx-wqe.h`, so it sits above both configuration data and packet-buffer/work-queue types.
- Pulls in `cvmx-helper-errata.h`, `-loop.h`, `-npi.h`, `-rgmii.h`, `-sgmii.h`, `-spi.h`, `-util.h`, and `-xaui.h`, making it the dependency hub for the helper subsystem.
- Depends on external implementation files to realize the declared orchestration functions.

## Integration Points
- This is the entry header most packet-I/O bring-up code should include.
- It is the type and dispatch contract shared by board helpers, media-specific helpers, and packet buffer management utilities.
- The common `link_info` representation is the main integration seam between PHY-side state and Octeon MAC/PKO configuration.

## Risks
- Because this header aggregates nearly the whole helper subsystem, even small type or prototype changes have broad blast radius.
- The `link_info` packing is compact but easy to misuse if callers treat speed or duplex as policy rather than synchronized hardware state.
- Interface-mode selection is foundational; a bad mode result routes the rest of initialization through the wrong helper family.

## Test/Build Signals
- Strong build signal comes from broad include coverage: many helper consumers will fail to compile if this API drifts.
- Runtime checks center on complete packet-I/O bring-up: correct interface counts, correct mode dispatch, and coherent link-state transitions across all supported media.
