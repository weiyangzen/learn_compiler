# Research: sources/linux/drivers/vdpa/pds/debugfs.h

## Purpose
This header declares the PDS vDPA debugfs helper API shared by auxiliary-driver setup and vDPA device lifecycle code.

## Important APIs/Data Structures
The declared functions create/destroy the debugfs root, add a PCI-device directory, add the identity file, add active vDPA device files, delete the vDPA debugfs subtree, and reset the subtree back to identity-only state. All per-device helpers take `struct pds_vdpa_aux *`.

## Control Flow
There is no executable control flow in the header. The intended sequence is root creation during module init, PCI-device and identity creation during auxiliary probe, config/VQ file creation during vDPA device add, reset during vDPA device delete, and root destruction during module exit.

## Dependencies
The header includes `linux/debugfs.h` and depends on the PDS auxiliary state type being visible to callers. Its implementation in `debugfs.c` also uses seq_file and virtio/PDS data structures.

## Integration Points
`aux_drv.c` uses root and identity helpers; `vdpa_dev.c` uses active-device add/reset helpers. This header keeps those call sites independent of debugfs implementation details such as file operations and seq handlers.

## Risks
The API exposes only broad add/delete/reset operations. If future code needs fine-grained debugfs entry lifetime management, the implementation will need additional tracking rather than relying on recursive removal.

## Test/Build Signals
Compile success validates that all helpers are implemented and exported within the composite `pds_vdpa` object. Runtime validation is performed by inspecting debugfs after auxiliary probe and after vDPA device add/delete.
