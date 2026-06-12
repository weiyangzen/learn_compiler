# Research: sources/linux/drivers/misc/mchp_pci1xxxx/mchp_pci1xxxx_gp.h

## Purpose
This shared header defines the data contract between the Microchip PCI1XXXX parent PCI driver and its auxiliary child drivers.

## Important APIs/Data Structures
`struct gp_aux_data_type` carries `irq_num`, `region_start`, and `region_length`. `struct auxiliary_device_wrapper` embeds an `auxiliary_device` and the data payload. The header includes spinlock, mutex, kthread, type, and auxiliary bus headers.

## Control Flow
There is no executable control flow. The parent allocates `auxiliary_device_wrapper`, fills `gp_aux_data`, and registers the embedded auxiliary device. Children use `container_of()` from the `auxiliary_device` back to the wrapper and read the payload.

## Dependencies
It depends on the auxiliary bus type definitions and kernel resource types. The included locking headers are broader than the structures require but align with the driver family.

## Integration Points
`mchp_pci1xxxx_gp.c` produces wrappers. `mchp_pci1xxxx_gpio.c` consumes MMIO start and IRQ number. `mchp_pci1xxxx_otpe2p.c` consumes MMIO start for the PF3 system register window.

## Risks
The wrapper ownership is tied to auxiliary device release; children must not free or persist wrapper pointers beyond device lifetime. `region_length` semantics should remain consistent if future child drivers start using it directly.

## Test/Build Signals
Compile success confirms consistent structure definitions across all three object files. Runtime validation is indirect through successful auxiliary probe of GPIO and OTP/EEPROM devices.
