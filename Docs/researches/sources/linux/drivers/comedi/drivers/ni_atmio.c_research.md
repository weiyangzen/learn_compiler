# Research: sources/linux/drivers/comedi/drivers/ni_atmio.c

## Purpose
This file is the ISA front-end for NI AT-MIO E-series boards. Its job is mostly board description, ISA PnP discovery, resource acquisition, IRQ hookup, and delegation into the shared E-series implementation included from `ni_mio_common.c`.

## Important APIs/data structures
- `ni_boards[]` is the central board table, carrying EEPROM device IDs, ISA PnP IDs, channel counts, range tables, FIFO depths, speeds, calibration DAC models, and optional 8255 support flags.
- `range_ni_E_ao_ext` defines the AO range table used by several boards.
- `ni_irqpin[]` translates ISA IRQ numbers to NI-specific interrupt pin indices expected by common code.
- `ni_isapnp_find_board()` probes ISA PnP devices, activates a matching board, and validates port/IRQ resources.
- `ni_atmio_probe()` reads EEPROM word 511 and matches it against `ni_boards`.
- `ni_atmio_attach()` bridges user-supplied or PnP-derived resources into `ni_E_init()`.

## Control flow
- The file first defines AT-specific board metadata, then literally includes `ni_mio_common.c`, making common E-series logic part of this compilation unit.
- Attach allocates shared private state, optionally auto-discovers a PnP board when no base address is provided, reserves I/O space, probes the board ID from EEPROM, optionally requests an IRQ, and then hands control to `ni_E_init()`.
- Detach calls `mio_common_detach()`, performs legacy detach cleanup, and detaches the PnP device if one was auto-activated.

## Dependencies
- Directly depends on Linux ISA PnP support and Comedi 8255 support.
- Indirectly depends heavily on the included `ni_mio_common.c` implementation for almost all AI/AO/DIO behavior.
- Uses EEPROM access helpers such as `ni_read_eeprom()` and shared private allocation such as `ni_alloc_private()`, both expected to come from the included common code.

## Integration points
- Registered as legacy `ni_atmio`.
- The ISA wrapper exposes only enough policy to select a board and obtain resources; feature behavior is inherited from the included common implementation.
- Boards with `.has_8255 = 1` advertise extended digital I/O support through the common E-series code path.

## Risks
- Several supported boards still have unknown ISA PnP IDs (`0x0000` placeholders), so auto-discovery is incomplete by design.
- The file’s behavior cannot be understood in isolation because most operational logic lives in the included `ni_mio_common.c`; this wrapper is thin but tightly coupled.
- IRQ validation depends on `ni_irqpin[]`, so unsupported but electrically possible IRQ numbers are rejected early.

## Test/build signals
- Build signal: compiles only when ISA PnP and the included common source are available; also exposes a PnP device ID table.
- Runtime signal: board probing depends on EEPROM ID 511, with explicit diagnostics for `255`, `0`, or unknown IDs.
- No self-tests are present here; success is mostly whether attach reaches `ni_E_init()` with a valid board and requested IRQ.
