# Research: sources/linux/drivers/firmware/efi/libstub/pci.c

## Purpose

This file implements an EFI-stub mitigation for early PCI DMA by disconnecting devices behind bridges and disabling bus mastering on PCI bridges before exiting boot services.

## Important APIs/Data Structures

- `efi_pci_disable_bridge_busmaster()` is the public helper.
- It locates handles implementing `EFI_PCI_IO_PROTOCOL_GUID`.
- It reads PCI class and command registers through `efi_pci_io_protocol_t`.
- It uses `disconnect_controller()` before clearing `PCI_COMMAND_MASTER` on bridge devices.

## Control Flow

The function first locates all PCI I/O handles. In the first pass, it skips bus 0 devices and VGA controllers, then disconnects remaining controllers from firmware drivers. In the second pass, it finds PCI-to-PCI bridges, reads the command register, clears the bus-master bit if set, and writes it back.

## Dependencies

It depends on EFI PCI I/O protocol definitions, PCI config constants, handle iteration helpers from `efistub.h`, and EFI boot services. The caller is `efi_exit_boot_services()` when `efi_disable_pci_dma` is enabled.

## Integration Points

This is integrated with the `efi=disable_early_pci_dma` and `efi=no_disable_early_pci_dma` command-line behavior. It is a pre-ExitBootServices hardening hook intended to prevent firmware-controlled bus mastering after the kernel starts taking over memory ownership.

## Risks

Disabling bus mastering is firmware- and topology-sensitive. VGA devices are deliberately skipped to preserve framebuffer access, which leaves a narrower DMA risk. Disconnecting controllers may have side effects on firmware protocols still expected by late stub code, so this runs just before boot-service exit.

## Test/Build Signals

Build signal is EFI stub compilation with PCI protocol definitions. Runtime signals include absence of firmware DMA corruption on affected systems and log messages only on locate/write failures. Hardware testing should cover systems with discrete GPUs, bridges behind root ports, and command-line toggles.
