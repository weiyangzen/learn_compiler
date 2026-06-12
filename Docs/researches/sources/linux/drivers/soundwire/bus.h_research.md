# Research: sources/linux/drivers/soundwire/bus.h

## Purpose
This private SoundWire header declares bus-core helpers, message structures, stream runtime structures, debugfs hooks, discovery hooks, transfer APIs, and clock/bandwidth helper prototypes shared by files in `drivers/soundwire`.

## Important APIs and Data Structures
- `struct sdw_msg` describes ordinary register transfers, including address, length, device number, page registers, flags, buffer, SSP sync, and paging state.
- `struct sdw_bpt_section` and `struct sdw_bpt_msg` describe bulk protocol transfer sections.
- `struct sdw_port_runtime`, `struct sdw_slave_runtime`, and `struct sdw_master_runtime` represent stream-time port, slave, and master participation.
- `struct sdw_transport_data` carries computed placement data for slave-port computation.
- Helper APIs include `sdw_fill_xport_params()`, `sdw_fill_port_params()`, `sdw_transfer()`, `sdw_transfer_defer()`, `sdw_fill_msg()`, and `sdw_compute_slave_ports()`.

## Control Flow
The header establishes shared contracts rather than standalone control flow. Master drivers call transfer and bus registration APIs, discovery code calls slave-add helpers, debugfs uses conditional hooks, and bandwidth allocation fills transport and port parameters through the inline helpers.

## Dependencies
The declarations depend on public SoundWire types such as `struct sdw_bus`, `struct sdw_slave`, `struct sdw_stream_runtime`, `struct sdw_transport_params`, and enums for data direction and register banks.

## Integration Points
- ACPI and OF discovery helpers are declared here for use by the core bus registration path.
- Debugfs hooks are real functions under `CONFIG_DEBUG_FS` and inline no-ops otherwise.
- Broadcast no-PM unlocked read/write helpers are exported for low-level tests and debug paths.
- Clock-stop and status helpers connect master PM/IRQ code to bus-core state handling.

## Risks
- This is a private header but contains static inline helpers that encode parameter-fill policy; changing fields here affects multiple manager drivers.
- `sdw_msg.addr` is 16-bit while `sdw_fill_msg()` accepts a 32-bit address and truncates after deriving page fields.
- Unlocked broadcast helpers require callers to already hold the correct serialization context.
- Conditional debugfs stubs can hide missing debugfs coverage in builds without `CONFIG_DEBUG_FS`.

## Test and Build Signals
- Header consistency is validated by compiling all SoundWire core and manager files.
- API compatibility should be checked when public SoundWire structures change.
- Tests should cover both debugfs-enabled and disabled builds and both ACPI-enabled and disabled builds.
