# Research: sources/linux/arch/mips/cavium-octeon/executive/cvmx-helper-board.c

## Purpose
Centralizes board-specific networking policy that the generic helper stack cannot infer from chip registers alone. It maps IPD ports to PHY addresses, supplies fallback link status, restricts interface port counts for specific boards, and selects the USB clock source by board type.

## Important APIs/Data Structures
- `cvmx_helper_board_get_mii_address(int ipd_port)`: board-type switch table for PHY bus/address mapping.
- `__cvmx_helper_board_link_get(int ipd_port)`: fallback link query for boards without a modern device-tree-driven PHY path.
- `__cvmx_helper_board_interface_probe(int interface, int supported_ports)`: board override for discovered port counts.
- `__cvmx_helper_board_usb_get_clock_type()`: maps board type to `enum cvmx_helper_board_usb_clock_types`.

## Control Flow
Each API first inspects `cvmx_sysinfo_get()->board_type`, then follows large switch statements with per-board exceptions. MII lookup returns either an encoded PHY address or `-1`. Link lookup returns a simulated 1 Gbps full-duplex link on the simulator, otherwise tries in-band GMX status for older CN3XXX/CN58XX/CN50XX families and returns link-down when no safe mechanism exists. Interface probing post-processes the generic port count to disable unsupported board connections. USB clock selection uses explicit board overrides and finally falls back to an Octeon-generation default.

## Dependencies
Uses `cvmx_sysinfo_get()`, helper IPD-port translation utilities, GMX in-band status CSRs, and board/bootinfo enums defined in Octeon headers.

## Integration Points
Generic helper files call into this module during interface probing and link-state handling, especially RGMII/SGMII MAC-mode paths. USB initialization code also consumes the clock-type helper.

## Risks
The file hardcodes board knowledge in switch statements, so new boards require source updates or behavior silently degrades. The deprecated link-status path warns that device-tree-based PHY integration should replace it. Incorrect MII mapping or link fallback can leave ports permanently down or falsely reported up.

## Test/Build Signals
Runtime diagnostics include `WARN_ONCE` for deprecated link-status usage and `cvmx_dprintf()` for unknown board types. There are no self-tests; practical validation comes from correct board-type population in `cvmx_sysinfo` and expected PHY/link behavior during helper initialization.
