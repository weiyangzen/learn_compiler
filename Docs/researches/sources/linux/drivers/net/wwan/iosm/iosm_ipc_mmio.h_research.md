# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_mmio.h

## Purpose
This header defines the IOSM MMIO scratchpad contract, including CP execution stages, IPC states, ROM exit codes, capability bits, offset bookkeeping, and exported MMIO helper APIs.

## Important APIs/Data Structures
Important enums are `ipc_mem_device_ipc_state`, `rom_exit_code`, and `ipc_mem_exec_stage`. `struct mmio_offset` stores resolved scratchpad offsets, and `struct iosm_mmio` stores the mapped base, chip-info metadata, context info address, MUX protocol, and feature flags. APIs cover init, PSI address publication, context address storage, CP version/status/stage reads, chip-info copy, IPC config, and capability update.

## Control Flow
MMIO is initialized immediately after PCIe resource mapping. IMEM then uses it to discover modem phase, provide boot data, publish shared-memory context in INIT, and query runtime capabilities before MUX creation.

## Dependencies
The header relies on kernel integer, DMA, physical address, and device types supplied by including code. It is consumed by IMEM, protocol, flash, and MMIO implementation.

## Integration Points
Execution-stage values drive `enum ipc_phase` mapping. Capability bits choose MUX protocol and UL credit behavior. ROM exit codes validate PSI transfer.

## Risks
The magic execution-stage values and capability masks are firmware ABI constants. Typos or incompatible firmware semantics can misclassify modem state.

## Test/Build Signals
Compile signals catch prototype drift. Runtime signals include stable stage transitions BOOT/PSI/EBL/RUN, valid IPC status reads, and correct MUX capability negotiation.
