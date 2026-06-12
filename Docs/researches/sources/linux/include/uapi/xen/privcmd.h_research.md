# Research: sources/linux/include/uapi/xen/privcmd.h

## Purpose
This UAPI header defines privileged Xen control ioctls for `/proc/xen/privcmd`, including hypercalls, foreign memory mapping, device-model operations, irqfd/ioeventfd assignment, and PCI GSI lookup.

## Important APIs/Data Structures
Key structs include `privcmd_hypercall`, `privcmd_mmap_entry`, `privcmd_mmap`, `privcmd_mmapbatch`, `privcmd_mmapbatch_v2`, `privcmd_dm_op`, `privcmd_mmap_resource`, `privcmd_irqfd`, `privcmd_ioeventfd`, and `privcmd_pcidev_get_gsi`. Ioctls are numbered under `'P'`.

## Control Flow
Privileged userspace issues hypercalls or maps foreign frames/resources, handles per-frame mapping errors in batch APIs, and configures device-model event delivery through irqfd/ioeventfd.

## Dependencies
It includes Linux types/compiler annotations and `<xen/interface/xen.h>` for Xen domain/PFN types.

## Integration Points
It integrates with Xen toolstacks, qemu device models, domain builders, and privileged management daemons.

## Risks
This is a high-privilege ABI; pointer validation, domain restriction, and frame error reporting are critical. Legacy `mfn` naming actually represents GFN and cannot be renamed due to ABI exposure.

## Test/Build Signals
Signals include Xen toolstack compilation, successful hypercall return propagation, batch mapping error arrays populated as documented, and correct irqfd/ioeventfd assignment/deassignment behavior.
