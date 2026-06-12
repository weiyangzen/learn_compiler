# Research: sources/linux/drivers/media/pci/ddbridge/ddbridge-mci.h

## Purpose
This header defines the DDBridge microcode interface ABI shared by the generic MCI transport and SX8 frontend logic.

## Important APIs/Data Structures
It declares MCI register offsets, control bits, command IDs, status codes, SX8 TS config bits, demod state values, and limits. `struct mci_command` and `struct mci_result` are packed command/result views using unions for command words, DVB-S/S2 search parameters, IQ mode, input enable, signal info, and IQ samples. `struct mci_base`, `struct mci`, and `struct mci_cfg` define shared state, per-frontend state, and frontend-type plug-in configuration. It declares `ddb_mci_cmd`, `ddb_mci_config`, `ddb_mci_attach`, and external `ddb_max_sx8_cfg`.

## Control Flow
There is no executable control flow in the header, but the struct layouts define the command flow that `ddbridge-mci.c` writes to hardware and `ddbridge-sx8.c` populates for tuning, status, and IQ operations.

## Dependencies
The header expects DDBridge/DVB types already available from includers. It uses `struct dvb_frontend`, `struct dvb_frontend_ops`, `struct ddb_input`, and `struct ddb_link`.

## Integration Points
`ddbridge-mci.c` implements generic transport. `ddbridge-max.c` attaches MCI frontends. `ddbridge-sx8.c` consumes the command/result ABI and exports the SX8 config referenced here.

## Risks
Firmware ABI drift is the major risk: field sizes, union offsets, and command IDs must match the microcode. Status helpers such as `MCI_SUCCESS` encode assumptions about unsupported status bits. SX8 mode constants are reused across transport configuration and frontend logic.

## Test/Build Signals
Compilation catches type visibility and declaration errors. Runtime validation requires successful MCI commands and meaningful status/signal results from SX8 hardware.
