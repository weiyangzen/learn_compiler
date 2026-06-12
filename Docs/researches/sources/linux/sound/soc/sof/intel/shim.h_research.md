# Research: sources/linux/sound/soc/sof/intel/shim.h

## Purpose
This header centralizes Intel SOF SHIM register offsets, register bit definitions, PCI power-management register constants, hardware IP version enumeration, and the Intel DSP hardware descriptor shared by Intel platform files.

## Important APIs/data structures
`enum sof_intel_hw_ip_version` names hardware generations from Tangier through ACE 4.0. SHIM macros define register offsets such as `SHIM_CSR`, `SHIM_IMRX`, `SHIM_IPCX`, and their bit fields for reset, stall, busy/done IPC, clock control, and DMA status. `struct sof_intel_dsp_desc` describes core counts, core masks, IPC registers/masks, ROM status, SSP and SoundWire layout, D0i3 offset, quirks, platform name, hardware version, and platform callbacks. `get_chip_info()` fetches `desc->chip_info` from platform data.

## Control flow
There is no standalone runtime flow. Platform source files populate `sof_intel_dsp_desc`; common HDA/Atom code reads its fields to drive boot, IPC, SoundWire, power-down, interrupt checking, and core-loader behavior. Register macros are used by MMIO helpers in platform implementations.

## Dependencies
The header depends on kernel bit macros and SOF core types supplied by including files. It declares `sof_tng_ops` and `tng_chip_info`, linking Tangier-specific code to other Intel SOF components.

## Integration points
This header is an integration contract between PCI descriptors, Intel platform DSP ops, Atom/HDA implementations, and common SOF core code. The descriptor callbacks let each hardware generation customize SoundWire IRQ handling, mic privacy, interrupt disable, code-loader initialization, and power management without changing generic flows.

## Risks
Register definitions are shared across multiple hardware generations whose bit semantics may differ; confusing BYT/Tangier-specific bits with HDA/cAVS bits can cause boot or IPC failures. Descriptor callback fields are optional, so callers must handle NULLs correctly. The hardware IP enum is used as capability classification and must stay in generation order expected by users.

## Test/build signals
Build signals are broad because many Intel SOF files include this header. Runtime signals include correct DSP generation identification, working IPC busy/done bits, successful core power sequencing, debug dumps, and SoundWire/mic privacy callbacks matching the selected descriptor.
