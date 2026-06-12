# Research: sources/linux/sound/pci/asihpi/hpioctl.h

## Purpose

`hpioctl.h` declares the ASI HPI Linux-facing probe, release, ioctl, lifecycle, and lower-message functions shared between the PCI/file-operation layer and the rest of the HPI stack.

## Important APIs and Data Structures

The header declares `asihpi_adapter_probe()`, `asihpi_adapter_remove()`, `asihpi_init()`, `asihpi_exit()`, `asihpi_hpi_release()`, `asihpi_hpi_ioctl()`, and `hpi_send_recv()`. It also defines `HOWNER_KERNEL` as the synthetic owner pointer for kernel-originated HPI calls.

## Control Flow

This header has no runtime control flow. The comments document that `hpi_send_recv()` is the no-file-descriptor path used by ALSA or other kernel callers, while user-space calls pass through ioctl handling with a real `struct file *` owner.

## Dependencies

The declarations require Linux `struct pci_dev`, `struct pci_device_id`, `struct file`, and HPI message/response types to be visible through includer context.

## Integration Points

The header is included by HPI implementation files that need to send messages or expose ASI adapter lifecycle hooks. `HOWNER_KERNEL` feeds directly into `hpimsgx.c` owner tracking and cleanup semantics.

## Risks

The owner sentinel is a raw pointer value; it must remain distinct from valid file pointers. Prototype changes here ripple into PCI driver setup, file operations, and the HPI wrapper API. The header does not contain include guards in the listed source, so repeated inclusion relies on compatible declarations rather than guard protection.

## Test and Build Signals

Build signals include no duplicate-incompatible declarations and correct linkage for all declared functions. Runtime signals are indirect: kernel HPI calls should not be associated with user file cleanup, while user release should clean only streams owned by that file.
