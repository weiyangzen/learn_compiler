# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_2_offset.h

## Purpose

This header defines the SDMA1 4.2 register offset map for the AMD GPU driver. It is a compile-time hardware contract: consumers include it to refer to SDMA1 registers by stable symbolic names instead of embedding numeric offsets in driver code. The comments identify the address block as `sdma1_sdma1dec` with base address `0x6180`; every exported register macro is an offset within that block.

The file is guarded by `_sdma1_4_2_0_OFFSET_HEADER` and contains no functions, executable code, structs, or enums. Its content is a flat list of `#define` constants generated or maintained from ASIC register specifications.

## Important APIs/Data Structures

The public API is the macro namespace:

- `mmSDMA1_*`: register offset constants. The file defines 505 such register offsets, starting with common SDMA control/status registers such as `mmSDMA1_UCODE_ADDR`, `mmSDMA1_VM_CNTL`, `mmSDMA1_CNTL`, `mmSDMA1_STATUS_REG`, and continuing through queue/context windows.
- `mmSDMA1_*_BASE_IDX`: paired base-index constants for each register macro. This file defines 505 paired base-index macros, all set to `0`.
- Repeated queue register families: `GFX`, `PAGE`, and `RLC0` through `RLC7` each define ring-buffer, indirect-buffer, doorbell, context-status, preemption, poll-address, AQL, minor-pointer-update, and mid-command data/control offsets.
- Common SDMA block registers include ucode access, VM context controls, virtualization controls, public/context register type descriptors, MMHUB control, power/clock/control registers, UTCL1 status and invalidation registers, atomic/preop registers, performance counters, EDC counters, error logging, and GPU IOV violation logging.

There are no C data structures in this file. The structure is encoded in macro naming and offset ranges: common block registers begin near `0x0000`, the GFX queue window begins at `0x0080`, PAGE at `0x00e0`, and RLC queue windows progress from `RLC0` at `0x0140` through `RLC7` at `0x03e0`.

## Control Flow

There is no runtime control flow. The only preprocessor control flow is the include guard:

- `#ifndef _sdma1_4_2_0_OFFSET_HEADER`
- `#define _sdma1_4_2_0_OFFSET_HEADER`
- macro declarations
- closing `#endif`

At compile time, including translation units receive symbolic register constants. At runtime, any reads, writes, polling, or firmware loading behavior is controlled by other driver code that uses these macros with AMDGPU register-access helpers.

## Dependencies

This header has no `#include` directives and no direct C dependencies. It depends conceptually on:

- The AMD ASIC register specification for SDMA1 version 4.2.
- The driver convention that `mm*` macros are offsets and `*_BASE_IDX` macros select a register base aperture.
- Companion headers in the same register family that usually provide bit masks, shifts, or related SDMA instance maps.
- Register read/write helper code elsewhere in the AMDGPU driver that knows how to combine a base index, block base, and offset into an MMIO access.

## Integration Points

The file integrates with AMDGPU SDMA initialization, firmware loading, queue setup, VM support, diagnostics, and power-management code by naming hardware registers for SDMA engine instance 1. Expected consumers use these macros to:

- Upload or address SDMA microcode via `UCODE_ADDR`, `UCODE_DATA`, and checksum/version registers.
- Configure SDMA VM, MMHUB, UTCL1, and address-translation behavior.
- Program GFX, PAGE, and RLC ring-buffer and indirect-buffer state.
- Configure doorbells, write-pointer polling addresses, AQL controls, context status, preemption, and CSA addresses for each queue window.
- Read status, error, EDC, performance, and virtualization violation registers during bring-up or debugging.

The macro names are part of a larger generated register namespace; changing names or numeric offsets can break build-time references or, worse, produce wrong hardware accesses while still compiling.

## Risks

- Offset correctness is critical. A wrong value can redirect MMIO operations to unrelated registers, causing hangs, bad DMA behavior, failed firmware initialization, or hard-to-debug GPU faults.
- The file encodes only offsets, not field layout. Consumers must pair it with the correct mask/shift definitions for SDMA1 4.2; mixing versions can compile but program incompatible hardware fields.
- All `_BASE_IDX` macros are `0`, so any future ASIC variant with multiple base apertures would need coordinated updates across generated offset headers and access helpers.
- The repeated GFX/PAGE/RLC register windows are regular but not abstracted. Manual edits risk copy/paste drift across queue instances.
- There is no local validation in the header. Integrity depends on generated-source provenance, compile coverage, and hardware or emulator tests in consumer paths.

## Test/Build Signals

- A basic compile signal is that translation units including this header continue to build with no undefined or redefined register macros.
- Stronger validation comes from AMDGPU driver build coverage for SDMA 4.2 paths that reference SDMA1 symbols specifically.
- Runtime validation should include SDMA firmware load, ring creation, doorbell programming, VM/memory-copy workloads, queue preemption, error logging, and suspend/resume or power-management paths on hardware matching this register version.
- Static checks can compare the 505 `mmSDMA1_*` offsets and their 505 paired `_BASE_IDX` macros against the authoritative register database used to generate the file.
- Because this file has no executable logic, unit tests are not expected here; meaningful test signals are compile-time symbol coverage and hardware-facing integration tests.
