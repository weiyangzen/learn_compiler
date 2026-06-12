# Research: sources/linux/drivers/comedi/drivers/das08_cs.c

## Purpose
`das08_cs.c` is the PCMCIA transport wrapper for the DAS08 family. It performs PCMCIA enumeration and resource enablement, selects the PCMCIA board descriptor, and then hands control to the common DAS08 attach logic.

## Important APIs/Data Structures
- `das08_cs_boards[]`: single-board metadata table for `"pcm-das08"`.
- `das08_cs_auto_attach()`: Comedi auto-attach entry used after PCMCIA enumeration.
- `driver_das08_cs`: `struct comedi_driver` instance for Comedi registration.
- `das08_cs_driver`: `struct pcmcia_driver` instance for Linux PCMCIA integration.
- `comedi_pcmcia_enable()` / `comedi_pcmcia_disable()`: resource lifecycle helpers.

## Control Flow
- PCMCIA core matches `das08_cs_id_table` and calls `das08_pcmcia_attach()`.
- `das08_pcmcia_attach()` delegates to `comedi_pcmcia_auto_config()`, which eventually invokes `das08_cs_auto_attach()`.
- `das08_cs_auto_attach()` sets `dev->board_ptr`, enables the PCMCIA function, extracts the I/O base from `link->resource[0]`, allocates DAS08 private state, and calls `das08_common_attach()`.
- Device removal flows through `comedi_pcmcia_auto_unconfig()` and `comedi_pcmcia_disable()`.

## Dependencies
- `comedi_pcmcia.h` for Comedi/PCMCIA glue.
- `das08.h` and the common implementation in `das08.c`.
- Linux PCMCIA device IDs and auto-config infrastructure.

## Integration Points
- Reuses the full shared implementation from `das08.c`; this file contributes transport setup only.
- The board descriptor selects `das08_pcm_encode12`, which is the main hardware-specific distinction pushed into the common AI decoder.
- The driver is integrated through `module_comedi_pcmcia_driver(...)`, not via legacy attach paths.

## Risks
- Resource handling depends on PCMCIA core state; if `resource[0]` is not configured as expected, the common attach path will operate on the wrong base.
- This board exposes only instruction-based support inherited from the common layer; the file comment explicitly notes that command support does not exist.
- The board table hardcodes a single variant, so any unmodeled PCMCIA board revision would need a new descriptor.

## Test/Build Signals
- Uses `MODULE_DEVICE_TABLE(pcmcia, ...)`, which is a strong build/integration signal for hotplug.
- Module description explicitly states it is the ComputerBoards DAS-08 PCMCIA driver.
- The in-source status comment says “works”.

