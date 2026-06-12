# Research: sources/linux/drivers/pci/controller/cadence/pcie-cadence-lga-regs.h

## Purpose
This header defines register offsets, constants, and bitfield encoders for the legacy Cadence PCIe local/global architecture used by the common Cadence host and endpoint drivers.

## Important APIs and Data Structures
Definitions cover link wait timing, local management base, vendor/subsystem ID, root-port requester ID, endpoint bus/device fields, endpoint PF/VF BAR config, endpoint function enable, root-complex BAR config, BAR control encodings, PTM response, endpoint function config-space base, ARI next-function control, root-port config-space base, address translation base, outbound/inbound region fields, link-down status, Detect.Quiet timing, maximum inbound/outbound regions, and normal message offsets.

## Control Flow
There is no runtime control flow. C files use these macros to compute register addresses and compose values for root-port identity, BAR aperture/control, config-space windowing, memory/IO outbound mappings, inbound BAR targets, endpoint BAR targets, and PCIe messages.

## Dependencies
The header includes Linux bitfield helpers and is included by `pcie-cadence.h`, making these constants available to both LGA host and endpoint code.

## Integration Points
`pcie-cadence.c` uses outbound and LTSSM macros. `pcie-cadence-host.c` uses root-port, BAR, PTM, link-down, and address translation macros. `pcie-cadence-ep.c` uses endpoint function, BAR, SR-IOV, inbound BAR, and message macros.

## Risks
Many macros encode shifted values rather than raw masks; passing already-shifted values would double-shift fields. LGA field positions differ from HPA, so sharing helpers across architectures without the proper macro family is unsafe. BAR aperture helpers subtract architecture-specific constants, making caller expectations important.

## Test and Build Signals
Compile coverage of Cadence LGA host and endpoint code validates definitions. Runtime confidence comes from successful config cycles, BAR sizing, endpoint function enable, MSI/INTx normal-message delivery, and address translation tests.
