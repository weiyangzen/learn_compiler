# Research: sources/linux/drivers/ipack/carriers/tpci200.h

## Purpose
This header defines the TEWS TPCI-200 carrier hardware contract used by `tpci200.c`: PCI IDs, BAR layout, register blocks, slot-space geometry, interrupt/status masks, and private driver structures.

## Important APIs/data structures
Important definitions include `TPCI200_NB_SLOT`, vendor/device/subvendor IDs, BAR constants, `struct tpci200_regs`, `struct slot_irq`, `struct tpci200_slot`, `struct tpci200_infos`, and `struct tpci200_board`. Register masks cover interrupt enables, reset bits, timeout/error status, slot interrupt bits, and local-address-space descriptor flags.

## Control flow
The header itself has no executable flow. It supplies constants that let the driver compute per-slot IO, ID, INT, MEM8, and MEM16 windows and manipulate status/control registers consistently.

## Dependencies
It includes Linux PCI, spinlock, byte-swap, MMIO, limits, and IPack headers. Those dependencies expose `struct pci_dev`, `struct resource`, `spinlock_t`, `ioread/iowrite` helpers, and `struct ipack_device`.

## Integration points
`tpci200.c` consumes these declarations to register a PCI driver and create IPack bus devices. The `slots[]` array in `struct tpci200_board` is the bridge between carrier hardware resources and child IPack devices.

## Risks
Incorrect register offsets or masks would affect hardware programming globally. The constants also encode fixed slot counts and BAR assignments, so changes must match the actual TPCI-200 hardware variant. Structure fields combine device lifetime, mapped memory, and IRQ state, making ownership discipline important.

## Test/build signals
Header correctness is signaled by successful compilation of `tpci200.c` and by runtime slot-space access matching expected IO/ID/INT/MEM address ranges on TPCI-200 hardware.
