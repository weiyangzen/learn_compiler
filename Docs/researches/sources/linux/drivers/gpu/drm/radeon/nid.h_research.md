# Research: sources/linux/drivers/gpu/drm/radeon/nid.h

## Purpose

`nid.h` is the Northern Islands/Cayman register and packet-definition header for the Radeon DRM driver. It centralizes MMIO offsets, bit masks, field encoders, PM4 packet builders, async-DMA packet builders, power-management registers, display AUX registers, VM registers, and Cayman hardware limit constants used by the C implementation files for NI-family GPUs and related Fusion parts.

## Important APIs/Data Structures

- Hardware capacity constants such as `CAYMAN_MAX_SH_GPRS`, `CAYMAN_MAX_BACKENDS`, `CAYMAN_MAX_SIMDS`, `CAYMAN_MAX_PIPES`, and `CAYMAN_MAX_TCC` define limits used when programming shader, render-backend, pipe, LDS, and cache topology.
- Register offset macros cover major blocks: `SRBM_*`, `VM_*`, `MC_*`, `HDP_*`, `GRBM_*`, `CP_*`, `DMA_*`, `UVD_*`, `AUX_*`, `CG_*`, and PCIe link-control registers.
- Bitfield helpers such as `REQUEST_TYPE(x)`, `PAGE_TABLE_DEPTH(x)`, `BANK_SELECT(x)`, `INSTANCE_INDEX(x)`, `NUM_PIPES(x)`, `RB_BUFSZ(x)`, and `DMA_PACKET(cmd, t, s, n)` encode values for hardware registers or command packets.
- PM4 helpers `PACKET0`, `PACKET2`, and `PACKET3` produce command processor packet headers; the many `PACKET3_*` definitions enumerate accepted packet opcodes and selected packet payload bits.
- DMA helpers `DMA_PACKET`, `DMA_IB_PACKET`, `DMA_PTE_PDE_PACKET`, `DMA_SRBM_POLL_PACKET`, and `DMA_SRBM_READ_PACKET` define the async-DMA command format.

## Control Flow

This header has no executable control flow. Its macros drive control flow in consumers by selecting hardware paths: status masks are polled during idle/reset flows, soft-reset masks select reset domains, VM invalidation bits trigger page-table cache flushes, PM4 packet opcodes select command-stream behavior, and DMA packet macros determine how indirect buffers, copies, fences, semaphores, traps, fills, and NOPs are emitted.

## Dependencies

- The file assumes Radeon packet type constants such as `RADEON_PACKET_TYPE0` and `RADEON_PACKET_TYPE3` and helper macros like `REG_SET` are available from other Radeon headers included by C users.
- It depends on the hardware register layout for Northern Islands/Cayman, Trinity/Fusion clock-management pieces, UVD, DCE6 AUX, and async DMA engines.
- Consumers depend on normal Radeon MMIO helpers (`RREG32`, `WREG32`, indexed CG/MC accessors, ring write helpers) to use these definitions.

## Integration Points

- NI initialization, reset, IRQ, VM, command processor, DMA, UVD, display, and power-management source files include this header to avoid open-coded register numbers.
- Command submission and ring code integrate through `PACKET0`, `PACKET2`, `PACKET3`, `PACKET3_SURFACE_SYNC`, event-write, wait, draw, and indirect-buffer opcode definitions.
- VM and memory-management code uses the `VM_L2_*`, `VM_CONTEXT*`, `MC_VM_*`, and protection-fault masks to configure GPU virtual memory and report faults.
- DPM/SMC code uses `SMC_MSG`, PLL, memory-clock, CAC, PCIe link, and thermal register definitions when programming power states.

## Risks

- Macro names are intentionally broad and some names are reused by other Radeon generation headers; including multiple generation headers in one translation unit can create collisions if not managed by established driver patterns.
- Bit shifts and masks are hardware ABI. A wrong field width or offset can silently program a valid but incorrect hardware value.
- Packet macros do not validate operands; callers must pass counts, opcodes, and register offsets that match the PM4 or DMA hardware contract.
- The header mixes several blocks and generations, including Cayman, DCE6, TN SMU, UVD, and PCIe definitions. Consumers must gate register use by ASIC family.

## Test/Build Signals

- Build signal: C files that include `nid.h` must compile without macro redefinition or missing dependency errors.
- Runtime signal: NI-family ring tests, DMA tests, VM fault handling, UVD bring-up, and DPM transitions exercise the packet and register definitions.
- Debug signal: hangs in GRBM/SRBM busy polling, VM invalidation timeouts, bad ring write pointers, or failed PCIe speed/width changes often point back to incorrect use of these register fields.
