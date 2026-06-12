# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-helper-board.h

## Purpose
Declares the board-specific hooks that let generic Octeon packet-I/O helper code adapt to actual board wiring. The file focuses on PHY address lookup, board-specific link reporting, interface port-count overrides, and USB clock description.

## Important APIs/Data Structures
- `cvmx_helper_board_get_mii_address(int ipd_port)` maps an IPD port to an MII/PHY address, including encoded bus number for multi-bus boards.
- `__cvmx_helper_board_link_get(int ipd_port)` returns a `union cvmx_helper_link_info` for boards whose PHY handling differs from the generic path.
- `__cvmx_helper_board_interface_probe(int interface, int supported_ports)` lets board code reduce the hardware-supported port count to the physically populated port count.
- `enum cvmx_helper_board_usb_clock_types`, `cvmx_helper_board_set_phy_link_flags_types_t`, and `CVMX_HELPER_BOARD_MGMT_IPD_PORT` capture board-level USB and management-port policy.

## Control Flow
The comments describe the intended call sequence clearly. Generic helper code probes an interface, derives a theoretical port count, then asks board code whether the board really exposes that many ports. Link-management flows later consult the board hook to translate an IPD port into PHY state, and special management or USB paths use the extra enums and fake-port constant to select alternate wiring.

## Dependencies
- Directly includes `cvmx-helper.h`, so it depends on `cvmx_helper_link_info` and the generic interface model definitions.
- The comments explicitly depend on bootloader-provided board type and revision information, even though that metadata is not defined here.
- PHY-management code must understand the encoded bus/address return value contract.

## Integration Points
- Called from the generic helper probe and link-management layers rather than from standalone drivers.
- Serves as the seam where per-board switch logic lives, isolating generic RGMII/SGMII/XAUI code from board-specific PHY wiring.
- The management-port sentinel is an integration hook for out-of-band MII paths that do not map cleanly to normal IPD numbering.

## Risks
- The file is all contract and no implementation, so the real risk is that board-specific code violates the documented conventions while still matching the prototypes.
- Returning the wrong PHY address, bus encoding, or supported-port count will misdirect all higher-level helper logic.
- The management fake-port constant is intentionally special-case; code that forgets to handle it can route requests into normal port math and corrupt behavior.

## Test/Build Signals
- Build signals are limited to consumers successfully compiling against the declarations and enums.
- Runtime validation comes from board bring-up: PHY discovery, reported link state, visible port count, and USB clock selection are the practical checks for this contract.
