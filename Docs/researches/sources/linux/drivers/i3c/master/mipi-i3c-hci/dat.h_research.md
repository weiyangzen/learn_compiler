# Research: sources/linux/drivers/i3c/master/mipi-i3c-hci/dat.h

## Purpose
This header defines the common Device Address Table abstraction for MIPI I3C HCI code. It exposes shared DAT flags and an operation table used by command and core logic without tying callers to a specific DAT layout.

## Important APIs/Data Structures
The global flags are `DAT_0_I2C_DEVICE`, `DAT_0_SIR_REJECT`, and `DAT_0_IBI_PAYLOAD`. `struct hci_dat_ops` provides `init`, `alloc_entry`, `free_entry`, address setters, flag setters/clearers, address-to-index lookup, and `restore`. `mipi_i3c_hci_dat_v1` is the exported implementation.

## Control Flow
Core and command code allocate a DAT entry when attaching devices or performing v1 DAA, set static or dynamic addresses, and toggle flags for I2C devices and IBI behavior. On resume, the cached DAT image can be restored to hardware.

## Dependencies
This header depends on `hci.h` word-bit helpers and the `struct i3c_hci` type. Concrete implementation uses Linux bitmap and MMIO APIs in `dat_v1.c`.

## Integration Points
`core.c` calls DAT init, allocation, free, flag mutation, and restore. `cmd_v1.c` uses DAT lookup and temporary entries for direct CCC and DAA. IBI request/enable/disable paths use DAT flags to accept payloads and reject or allow SIR events.

## Risks
The abstraction currently has one implementation and assumes callers understand when DAT is required. v2 command descriptors address devices directly, but some common core paths still call v1 DAT helpers for IBI state, making mixed-version behavior a validation point.

## Test/Build Signals
Build coverage comes from compiling `dat_v1.c` and HCI core users. Runtime signals include successful device attach/detach, DAA temporary slot allocation, I2C static address entries, SIR enable/disable behavior, and DAT restoration after runtime resume.
