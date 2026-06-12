# Research: sources/linux/drivers/i3c/master/mipi-i3c-hci/dct.h

## Purpose
This header exposes the Device Characteristics Table reader used by the MIPI I3C HCI v1 DAA path to inspect newly addressed devices.

## Important APIs/Data Structures
The single API is `i3c_hci_dct_get_val(struct i3c_hci *hci, unsigned int dct_idx, u64 *pid, unsigned int *dcr, unsigned int *bcr)`. It returns the provisioned ID, device characteristics register, and bus characteristics register from a DCT entry.

## Control Flow
Callers provide a DCT index after hardware has populated the table during address assignment. The implementation reads the entry and decodes fields into caller-owned output variables.

## Dependencies
The header depends on `struct i3c_hci`, which is declared in `hci.h` before inclusion by users. The implementation relies on MMIO reads and the HCI word-mask helpers.

## Integration Points
`cmd_v1.c` calls this helper after a successful address-assignment command in DAA to log PID/DCR/BCR before registering the device with the I3C core.

## Risks
The API has no explicit bounds checking in the declaration; callers must pass a valid DCT index and ensure `hci->DCT_regs` points to a readable table. It is currently a read/logging aid rather than a complete device registration data path.

## Test/Build Signals
Build coverage is through `dct_v1.c` and v1 command handling. Runtime signals are DAA debug messages that include decoded PID, DCR, and BCR values.
