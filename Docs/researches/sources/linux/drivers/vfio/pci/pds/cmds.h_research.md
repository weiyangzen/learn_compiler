# Research: sources/linux/drivers/vfio/pci/pds/cmds.h

## Purpose
This header declares the PDS VFIO command API used by the PCI driver, live migration file layer, and dirty logging layer.

## Important APIs/Data Structures
- Client lifecycle: `pds_vfio_register_client_cmd()` and `pds_vfio_unregister_client_cmd()`.
- Device control: `pds_vfio_suspend_device_cmd()` and `pds_vfio_resume_device_cmd()`.
- Migration data commands: state size, save state, restore state, and host VF LM status.
- Dirty tracking commands: status, enable, disable, and seq/ack bitmap transfer.

## Control Flow
The header itself has no runtime flow, but it defines the callable boundary to `cmds.c`. Higher layers call these APIs while holding `state_mutex` as appropriate to serialize VFIO migration and logging operations.

## Dependencies
It relies on forward-visible `struct pds_vfio_pci_device` from local driver code and PDS enum types such as `enum pds_lm_host_vf_status` from included PDS headers in users of this header.

## Integration Points
`pci_drv.c` uses the client registration declarations, `lm.c` uses migration and suspend/resume declarations, and `dirty.c` uses dirty status/enable/disable/seq-ack declarations.

## Risks
The prototypes expose firmware command details such as DMA addresses, SGE counts, bitmap offsets, lengths, and read-vs-ack direction. Callers must validate those values before invoking the command layer.

## Test/Build Signals
Compile success confirms all command users agree on prototypes. Runtime validation belongs to the implementation reports: successful probe/remove, migration transitions, and dirty logging operations.
