# Research: sources/linux/drivers/net/wireless/st/cw1200/fwio.h

## Purpose
This header declares the firmware-loading API and names the firmware/SDD files used by CW1200 hardware revisions.

## Important APIs/data structures
It defines bootloader, firmware, and SDD filename macros for CW1x60 and CW1200 cut 1.0, 1.1, 2.0, and 2.2. Public functions are `cw1200_load_firmware(struct cw1200_common *priv)` and `cw1200_dpll_from_clk(u16 clk)`. It also defines SDD TLV element IDs for PTA configuration and reference frequency.

## Control flow
The header has no executable flow, but `fwio.c` uses the firmware constants to select files during probe, and `sta.c` uses SDD element IDs while parsing the SDD data during MAC setup.

## Dependencies
It forward-relies on `struct cw1200_common` being declared by including code. The DPLL helper is implemented in `main.c`; the firmware loader is implemented in `fwio.c`.

## Integration points
`main.c` includes the header to call firmware loading and export DPLL calculation. `sta.c` includes it for SDD parsing. The selected SDD path becomes part of `struct cw1200_common` state used by later WSM configuration.

## Risks
Firmware filenames are ABI-like strings for userspace firmware lookup. Renaming them breaks probe unless corresponding firmware files or platform overrides are provided. The SDD IDs must stay consistent with the binary SDD format.

## Test/build signals
Compilation verifies function declarations. Runtime signals are successful firmware request by selected filename and successful SDD request/parsing during `cw1200_setup_mac`.
