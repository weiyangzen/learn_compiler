# Research: sources/linux/drivers/i3c/master/mipi-i3c-hci/cmd_v1.c

## Purpose
This file implements command descriptor preparation for MIPI I3C HCI v1.0/v1.1. It translates I3C core requests into v1 immediate, regular, combo, address-assignment, and internal-control descriptor layouts, then exports `mipi_i3c_hci_cmd_v1`.

## Important APIs/Data Structures
The file defines v1 descriptor field macros such as `CMD_I0_*`, `CMD_R0_*`, `CMD_A0_*`, and `CMD_R1_DATA_LENGTH`. `enum hci_cmd_mode` selects SDR/I2C speed encodings. Main hooks are `hci_cmd_v1_prep_ccc()`, `hci_cmd_v1_prep_i3c_xfer()`, `hci_cmd_v1_prep_i2c_xfer()`, and `hci_cmd_v1_daa()`.

## Control Flow
Speed helpers derive a mode from `bus->scl_rate`. CCC preparation rejects raw CCC framing, resolves direct CCC destinations through the DAT, and uses immediate descriptors for writes of up to four bytes or regular descriptors otherwise. Private I3C/I2C preparation follows the same immediate-versus-regular split. DAA repeatedly allocates a temporary DAT entry, asks the core for a free address, submits one address-assignment command, reads DCT PID/BCR/DCR for logging, frees the temporary DAT entry, and registers the new device until the controller reports no more devices.

## Dependencies
It depends on `hci.h`, `cmd.h`, `dat.h`, and `dct.h`, plus Linux I3C master APIs. Direct CCC and DAA paths require `mipi_i3c_hci_dat_v1` because v1 descriptors address devices through DAT indexes.

## Integration Points
`core.c` selects this operation table when the HCI capability command size is v1. `i3c_hci_process_xfer()` queues descriptors through PIO or DMA and waits for completion. `dat_v1.c` owns DAT allocation and address lookup; `dct_v1.c` reads device characteristics after DAA.

## Risks
Raw CCC support is explicitly unsupported for v1 and returns `-EINVAL`. DAA is intentionally simple, assigning one device per loop with temporary DAT churn. Immediate-write paths set `xfer->data = NULL`, so transport code must treat consumed payloads as descriptor-embedded data. DAT lookup failure for a direct CCC becomes a command preparation failure.

## Test/Build Signals
Build requires the HCI driver to compile with v1 command descriptors. Runtime evidence includes successful bus initialization on v1/v1.1 hardware, CCC transfers using both immediate and regular paths, and DAA logs showing assigned addresses and DCT-derived PID/BCR/DCR.
