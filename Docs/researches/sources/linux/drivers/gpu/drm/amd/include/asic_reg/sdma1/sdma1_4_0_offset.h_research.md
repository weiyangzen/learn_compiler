# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_0_offset.h

## Purpose

This generated AMDGPU register header maps SDMA1 4.0 register names to register offsets within the `sdma1_sdma1dec` block. The comment identifies the block base address as `0x5180`; each `mmSDMA1_*` macro is an offset relative to that base, and each corresponding `mmSDMA1_*_BASE_IDX` macro is `0`.

The file gives driver code stable symbolic names for SDMA1 4.0 registers without embedding raw offsets throughout the C implementation.

## Important APIs/Data Structures

- Include guard: `_sdma1_4_0_OFFSET_HEADER`.
- Address macros: `mmSDMA1_UCODE_ADDR`, `mmSDMA1_CNTL`, `mmSDMA1_STATUS_REG`, `mmSDMA1_UTCL1_CNTL`, `mmSDMA1_PERFMON_CNTL`, and all other `mmSDMA1_*` offset constants.
- Base-index macros: every register has a paired `mmSDMA1_*_BASE_IDX`, currently `0`, for register-access helpers that select an MMIO aperture or register base.
- Public/common register region: offsets `0x0000` through roughly `0x0061` cover microcode, VM, virtualization, context/public register classification, power/clock/control, GB address config, status, EDC, atomic, UTCL1, error logging, perf counters, MMHUB trust level, IOV violation logging, and EA DBIT address registers.
- Queue-context regions: GFX starts at `0x0080`, PAGE at `0x00e0`, RLC0 at `0x0140`, and RLC1 at `0x01a0`.

## Control Flow

There is no runtime control flow. The header participates in register access through compile-time macro expansion. A typical consumer passes an offset macro and its base index to AMDGPU register read/write helpers, while separate shift/mask macros encode field-level updates.

The register ordering is structured. Common SDMA1 registers appear first, followed by repeated queue-context blocks. Each queue block follows the same broad pattern: ring-buffer control/base/read-pointer/write-pointer registers, indirect-buffer registers, skip/context/doorbell registers, status/log/watermark/offset registers, context-save addresses, preempt and dummy registers, write-pointer poll address registers, AQL/minor-pointer update, and mid-command data/control registers.

## Dependencies

This file has no direct `#include` dependencies. Its meaningful dependencies are:

- AMDGPU register access macros/functions that understand `mm...` offset and `..._BASE_IDX` naming.
- `sdma1_4_0_sh_mask.h` for interpreting or updating bitfields at these offsets.
- `sdma1_4_0_default.h` for reset/default values associated with the same register names.

It should not be mixed casually with another SDMA1 offset header that defines the same `mmSDMA1_*` names for a different hardware version.

## Integration Points

This header is an integration boundary between hardware register documentation and SDMA driver code. It lets driver logic program SDMA1 microcode access registers, VM context registers, power/control knobs, UTCL1 behavior, atomics, performance counters, and per-queue ring state through symbolic names.

The queue regions integrate with SDMA ring management for GFX, PAGE, RLC0, and RLC1 contexts. Runtime code can program each queue's base addresses, read/write pointers, doorbell offset, context-save area, AQL control, and preemption state using the same naming pattern with a different queue prefix.

## Risks

- The base address is SDMA1 4.0-specific. A different ASIC version may use a different base or queue layout even when macro names overlap.
- The file defines raw offsets, not byte addresses. Register helper conventions determine whether the offset is scaled or combined with a base address.
- Queue block repetition can hide copy/paste mistakes in consumers; using an RLC0 macro while configuring RLC1 would compile but program the wrong queue.
- `BASE_IDX` is uniformly `0` here. If future register blocks require multiple base indices, hard-coded assumptions in consumers could break.

## Test/Build Signals

- Build signal: AMDGPU code that includes this header should compile without macro redefinition conflicts for the selected ASIC family.
- Static signal: macro names should line up with the matching default and shift/mask headers.
- Runtime signal: SDMA1 4.0 initialization, microcode loading, ring creation, doorbell programming, VM interactions, and register dumps should access the intended offsets.
- Hardware or emulator register-read tests are more meaningful than unit tests because the file contains only preprocessor constants.
