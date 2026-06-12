# Research: sources/linux/drivers/i3c/master/mipi-i3c-hci/hci.h

## Purpose
This is the central private header for the MIPI I3C HCI driver. It defines register-access helpers, descriptor word macros, the main controller state, the generic transfer object, transport operations, per-device private state, quirks, and cross-file function declarations.

## Important APIs/Data Structures
`struct i3c_hci` embeds `i3c_master_controller` and stores MMIO section bases, selected `hci_io_ops` and `hci_cmd_ops`, locks, capabilities, DAT/DCT metadata, version, dynamic address, and vendor IDs. `struct hci_xfer` carries command descriptor words, response, payload pointer/length, completion, timeout, and PIO/DMA-specific state. `struct hci_io_ops` abstracts PIO versus DMA. `struct i3c_hci_dev_data` stores DAT index and IBI data pointer. Quirk bits cover raw CCC, AMD PIO/timing/threshold handling, and runtime PM behavior.

## Control Flow
All HCI implementation files share `struct i3c_hci`. Core code fills version/capability/register fields, selects command and I/O hooks, and uses `hci_xfer` objects for every transaction. PIO and DMA backends use the union fields inside `hci_xfer` for their queueing models.

## Dependencies
The header includes Linux MMIO APIs and expects Linux I3C, I2C, device, completion, spinlock, and atomic types from including translation units. It declares external transport operation tables from `pio.c` and `dma.c`.

## Integration Points
Every file in the MIPI HCI subset includes this header. PCI glue calls exported runtime PM helpers. AMD quirk functions are declared here and implemented in `hci_quirks.c`.

## Risks
Macros such as `reg_read()` rely on a local variable named `hci`, which is concise but easy to misuse outside established patterns. `hci_xfer` overlays PIO and DMA state in a union, so a transfer must only be owned by one backend. Quirk bits are platform contract points and can change initialization, timing, and PM behavior.

## Test/Build Signals
Compilation of any HCI backend validates this header. Runtime signals include correct register access across core, PIO, DMA, quirk, and extended-capability code, plus stable transfer completion under both backend implementations.
