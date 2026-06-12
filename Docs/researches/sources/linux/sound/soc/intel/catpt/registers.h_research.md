# Research: sources/linux/sound/soc/intel/catpt/registers.h

## Purpose
`registers.h` defines the CATPT hardware register map and MMIO helper macros for SHIM, PCI configuration, DMA, SSP, SRAM sizing, and address-domain conversion. It is the low-level hardware access contract for the CATPT driver.

## Important APIs/Data Structures
Important constants include SHIM register offsets (`CS1`, `ISC`, `IPCC`, `IPCD`, `CLKCTL`, `HMDC`), IPC busy/done bits, PCI PM/VDRTCTL offsets, LPT/WPT SRAM gate masks, default SHIM/SSP register values, memory block size, DSP DRAM offset, DMA/SSP register sizes, and helper macros such as `catpt_shim_addr()`, `catpt_dma_addr()`, `catpt_ssp_addr()`, `catpt_inbox_addr()`, `catpt_outbox_addr()`, `catpt_readl_shim()`, `catpt_updatel_pci()`, and polling wrappers.

## Control Flow
The file itself has no runtime control flow, but its macros drive power, IPC, DMA, SSP, and coredump operations. Power sequencing uses VDRTCTL and PMCS macros. IPC uses IPCC/IPCD and mailbox address helpers. SRAM power management uses mask and size macros derived from `catpt_spec`.

## Dependencies
It depends on Linux bit operations, iopoll helpers, and PCI UAPI register constants. It assumes `struct catpt_dev` contains `lpe_ba`, `pci_ba`, `spec`, and IPC config fields.

## Integration Points
All CATPT implementation files include this header either directly or through `core.h`. `dsp.c` uses most register defaults and bit masks; `ipc.c` uses IPC registers and mailbox helpers; `loader.c` uses host/DSP offset conversion; `pcm.c` reads firmware-provided position/volume register addresses through `lpe_ba`.

## Risks
Macros perform raw MMIO without type checking and may evaluate arguments in update expressions. Platform-specific masks must match `catpt_spec`; using LPT masks on WPT or vice versa would gate the wrong SRAM blocks. `catpt_to_host_offset()` and `catpt_to_dsp_offset()` assume the DSP DRAM alias is represented by bit `0x400000`.

## Test/Build Signals
Build signals are clean macro expansion across all users. Runtime signals include successful register polling without timeouts, correct mailbox addresses from firmware config, and no coredump/register read faults.
