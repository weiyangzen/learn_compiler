# Research: sources/linux/drivers/pci/controller/pci-xgene-msi.c

## Purpose
This file implements the APM X-Gene v1 PCIe MSI controller. It allocates MSI vectors, composes MSI messages targeting X-Gene termination registers, handles chained GIC interrupts for MSI frames, and exposes a PCI MSI parent irqdomain.

## Important APIs/data structures
`struct xgene_msi` stores the MSI parent domain, doorbell base physical address, mapped MSI registers, allocation bitmap, bitmap mutex, and 16 GIC IRQs. `xgene_msi_domain_ops` allocates and frees hardware MSI numbers. `xgene_msi_parent_ops` advertises PCI MSI/MSI-X support. `compute_hwirq()` encodes frame, register index, and data into the reduced hardware IRQ number used by the domain.

## Control flow
Probe allocates the global controller object, maps the MSI register resource, records its physical base as the MSI address, allocates the bitmap, creates the MSI parent domain, and sets up 16 chained GIC handlers. Handler setup clears stale read-to-clear MSI registers before installing handlers, records each GIC IRQ, disables balancing, assigns IRQ affinity based on frame number, and hooks `xgene_msi_isr()`.

When an MSI fires, the chained handler reads the frame pending register, scans pending MSInIRx registers, converts each bit to an hwirq, and dispatches through the MSI domain. MSI message composition chooses a frame based on the interrupt's effective CPU affinity so messages can be retargeted by regenerating address/data.

## Dependencies
The driver depends on platform resources, OF matching, PCI MSI infrastructure, IRQ domains, chained IRQ support, CPU affinity APIs, bitfield helpers, and the X-Gene register layout where reads acknowledge pending MSI state.

## Integration points
The built-in platform driver matches `apm,xgene1-msi`. The X-Gene PCIe host driver can defer probing until this MSI domain is visible. Devices behind the host bridge receive MSI/MSI-X messages through the `DOMAIN_BUS_PCI_MSI` parent domain.

## Risks
The file uses a single global `xgene_msi_ctrl`, so it assumes one controller. MSI capacity is deliberately reduced by the static CPU/frame partitioning scheme. The ISR reads registers with clear-on-read side effects, so diagnostic reads can consume pending interrupts. Affinity setup assumes enough possible CPUs and a stable mapping of GIC IRQ frames to CPUs.

## Test/build signals
Build signals include `builtin_platform_driver(xgene_msi_driver)` and the OF match table. Runtime signals include "APM X-Gene PCIe MSI driver loaded", absence of "Failed to clear spurious IRQ", successful creation of a PCI MSI parent domain, and correct MSI/MSI-X delivery from endpoint drivers.
