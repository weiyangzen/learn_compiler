# Research: sources/linux/include/linux/pds/pds_auxbus.h

## Purpose
Defines the PDS auxiliary-bus bridge used to expose VF-backed or client-facing PDS subdevices through Linux `auxiliary_device`.

## Important APIs/Data Structures
`struct pds_auxiliary_dev` embeds `struct auxiliary_device`, carries the VF `struct pci_dev *vf_pdev`, and stores the firmware-assigned `client_id`. `pds_client_adminq_cmd()` is the exported helper for auxiliary clients to send a wrapped AdminQ request and receive a completion.

## Control Flow
A PDS core driver creates and registers a `pds_auxiliary_dev`; client drivers bind through the auxiliary bus and use `pds_client_adminq_cmd()` to route commands through the owning core device. The call carries a request union, request length, response union, and flags, leaving transport and synchronization to the implementation outside this header.

## Dependencies
The header includes `linux/auxiliary_bus.h` and relies on `struct pci_dev`, `union pds_core_adminq_cmd`, and `union pds_core_adminq_comp` being visible to includers through nearby PDS headers.

## Integration Points
This is the small public handoff between PDS core and feature drivers such as vDPA, VFIO live migration, or firmware-control clients. The `client_id` ties auxiliary-device identity to AdminQ client registration state.

## Risks
The header does not enforce request length versus union layout or lifetime rules for `vf_pdev` and the embedded auxiliary device. Client code must avoid issuing AdminQ operations after unregister or client-id invalidation.

## Test/Build Signals
Build coverage should ensure the auxiliary device type and AdminQ helper prototypes compile for PDS client drivers. Runtime validation requires binding an auxiliary client and checking successful command routing and unregister behavior.
