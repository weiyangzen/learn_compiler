# Research: sources/linux/arch/um/drivers/vfio_user.h

## Purpose
- Defines the host-side VFIO device descriptor and the helper API shared by the UML VFIO kernel wrapper.

## Important APIs/Data Structures
- Key types include declared structs `uml_vfio_user_device`.
- Primary callable surface includes `uml_vfio_user_open_container`, `uml_vfio_user_setup_iommu`, `uml_vfio_user_get_group_id`, `uml_vfio_user_open_group`.

## Control Flow
- This header has no standalone runtime path; consumers either expand its macros/inlines at compile time or link against the extern declarations it advertises.

## Dependencies
- Driver dependencies lean on the UML host abstraction layer (`os.h`, `um_malloc.h`, IRQ helpers, or logic-I/O helpers) rather than direct host syscalls alone.

## Integration Points
- Its closest integration surface is `sources/linux/arch/um/drivers/vfio_user.c and sources/linux/arch/um/drivers/vfio_kern.c`, which provides the corresponding declarations or implementation half for this file.

## Risks
- Host resource management is a primary risk area here: short I/O, failed ioctls, or incomplete cleanup can leak descriptors or leave guest-visible state inconsistent.
- Interrupt and event ordering matter; races around pending state, suspension, or asynchronous wakeups would likely manifest as lost or duplicated work.

## Test/Build Signals
- There are no self-tests in the header itself; successful compilation of its includers is the main signal that its contract is still valid.
