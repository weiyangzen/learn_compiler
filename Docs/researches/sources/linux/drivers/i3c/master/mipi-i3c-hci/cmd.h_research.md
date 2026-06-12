# Research: sources/linux/drivers/i3c/master/mipi-i3c-hci/cmd.h

## Purpose
This header defines the common command and response descriptor contract used by the MIPI I3C HCI core. It isolates descriptor bits shared by HCI command formats and exposes an operation table so the core can use either v1/v1.1 or v2 command encoding.

## Important APIs/Data Structures
`CMD_0_TOC`, `CMD_0_ROC`, `CMD_0_ATTR`, and `CMD_0_TID` are word-0 fields manipulated by core transfer setup independent of descriptor version. `RESP_STATUS`, `RESP_TID`, and `RESP_DATA_LENGTH` decode response descriptors. `enum hci_resp_err` maps HCI response status values to driver-visible error classes. `hci_get_tid()` allocates 4-bit transaction IDs from `i3c_hci.next_cmd_tid`. `struct hci_cmd_ops` contains `prep_ccc`, `prep_i3c_xfer`, `prep_i2c_xfer`, and `perform_daa` hooks.

## Control Flow
The core builds a `struct hci_xfer`, then calls a selected `hci_cmd_ops` implementation to fill `cmd_desc[]` and `cmd_tid`. The transport layer later matches responses using `RESP_TID` and reports errors through `RESP_STATUS`.

## Dependencies
The header depends on descriptor word helpers from `hci.h`, Linux bitfield helpers, and I3C core types such as `i3c_dev_desc`, `i2c_dev_desc`, and `i3c_hci`.

## Integration Points
`core.c` stores either `mipi_i3c_hci_cmd_v1` or `mipi_i3c_hci_cmd_v2` in `hci->cmd`. `pio.c` and `dma.c` consume the resulting descriptor words and response helpers. `cmd_v1.c` and `cmd_v2.c` provide the exported operation tables.

## Risks
The transaction ID space is only four bits, so correctness depends on transport serialization and response ordering. Several response error values alias across transfer classes, so callers must interpret them in context. Descriptor bit definitions must remain aligned with `hci.h` word-index macros.

## Test/Build Signals
Compile coverage comes from building the MIPI I3C HCI driver and both command implementations. Useful runtime signals are debug logs showing command IDs, transaction IDs, and response status handling during CCC, I3C, I2C, and DAA operations.
