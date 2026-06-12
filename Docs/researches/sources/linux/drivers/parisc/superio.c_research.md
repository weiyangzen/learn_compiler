# Research: sources/linux/drivers/parisc/superio.c

## Purpose
`superio.c` supports the National Semiconductor NS87560 Super I/O chip used in HP PA-RISC workstations. It initializes the nonstandard legacy I/O function, programs its internal PICs and routing registers, remaps IDE/USB/serial/parallel interrupts, and registers serial and parallel legacy ports.

## Important APIs/Data Structures
- `sio_dev` is the global `struct superio_device` storing PCI function pointers, BAR-derived port bases, ACPI base, and initialization state.
- `superio_interrupt()` polls the master 8259 PIC and dispatches local IRQs through `generic_handle_irq()`.
- `superio_init()` is a final PCI fixup for the legacy I/O function and performs hardware routing/PIC setup.
- `superio_fixup_irq()` is called by IOSAPIC code to register SuperIO PCI functions and return local IRQ numbers.
- `superio_interrupt_type` masks/unmasks local IRQs in the SuperIO PIC.
- `superio_serial_init()` and `superio_parport_init()` register 8250 serial and PC parallel ports.

## Control Flow
Early PCI fixup forces the NS87415 IDE function into native mode. IOSAPIC IRQ fixup calls `superio_fixup_irq()` for SuperIO functions, saving the legacy I/O and USB devices and assigning IDE/USB local IRQs. The final PCI fixup `superio_init()` uses the USB IOSAPIC IRQ as the parent interrupt, redirects USB to the local PIC, reads BARs, requests PIC/ACPI I/O regions, enables the legacy function, programs routing registers and 8259 PICs, enables USB regulation, requests the parent IRQ, and marks SuperIO IRQs enabled. The PCI driver probe then initializes serial and parallel ports for the legacy I/O function and leaves IDE/USB to their normal drivers.

## Dependencies
The file depends on PCI fixup and driver infrastructure, IOSAPIC's SuperIO special handling, PA-RISC I/O port accessors, `asm/superio.h` register/IRQ constants, serial 8250 setup, parport PC probing, IRQ core APIs, and legacy 8259 command semantics.

## Integration Points
`iosapic.c` detects SuperIO PCI devices and delegates IRQ assignment to `superio_fixup_irq()`. Serial and parallel subsystems receive port registrations from this driver. IDE and USB devices keep being claimed by their normal PCI drivers after this file has fixed routing.

## Risks
The hardware violates normal PCI interrupt routing by funneling all functions through function 1, so initialization order is fragile. The driver uses one global device instance and several `BUG_ON()` checks. Local IRQs outside 1,3-7 are rejected, and slave PIC interrupts are treated as errors. BARs and routing values are hard-coded to HP's wiring assumptions.

## Test/Build Signals
Runtime signals include "Found NS87560 Legacy I/O device", printed serial/parallel/floppy/ACPI bases, USB regulator status, parent IRQ request success, working ttyS0/ttyS1 and parallel port registration, and IDE/USB interrupt delivery through the SuperIO PIC. Build coverage should include `CONFIG_SUPERIO`, `CONFIG_SERIAL_8250`, and `CONFIG_PARPORT_PC` combinations.
