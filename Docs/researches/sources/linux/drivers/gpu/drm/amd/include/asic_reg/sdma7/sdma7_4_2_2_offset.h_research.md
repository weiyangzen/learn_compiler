# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma7/sdma7_4_2_2_offset.h

## Purpose

This generated AMDGPU register header publishes SDMA7 4.2.2 register offsets for the DRM driver. It is a data-only hardware map: the file contains the AMD license block, an include guard, address-block comments, and preprocessor macros that bind symbolic SDMA7 register names to numeric offsets.

The sole address block is `sdma7_sdma7dec` with base address `0x7d000`. The register coverage spans SDMA microcode access, VM and virtualization controls, power/clock/status registers, UTCL1/cache and error reporting state, performance counters, and queue-context register sets for GFX, PAGE, and RLC0 through RLC7.

## Important APIs/Data Structures

- Header guard: `_sdma7_4_2_2_OFFSET_HEADER`.
- Register offset macros use the `mmSDMA7_...` naming form. Examples include `mmSDMA7_UCODE_ADDR`, `mmSDMA7_VM_CNTL`, `mmSDMA7_CNTL`, `mmSDMA7_GFX_RB_CNTL`, `mmSDMA7_PAGE_IB_BASE_LO`, and `mmSDMA7_RLC7_MIDCMD_CNTL`.
- Every visible offset macro has a companion `_BASE_IDX` macro. In this file, those base-index values are consistently `1`, matching the single SDMA7 address block.
- The common block starts at offset `0x0000` with microcode address/data registers and continues through VM context, VF/virtual reset, register-type classification, MMHUB, power, clock, status, EDC, atomic, UTCL1, physical address, error log, dummy, performance counter, GPU IOV, and EA double-bit address registers.
- The GFX queue block begins at `0x0080`; the PAGE queue block begins at `0x00d8`; RLC queue blocks begin at `0x0130`, `0x0188`, `0x01e0`, `0x0238`, `0x0290`, `0x02e8`, `0x0340`, and `0x0398` for RLC0 through RLC7.
- Each queue block follows a repeated pattern: ring-buffer control/base/read pointer/write pointer registers, write-pointer polling registers, indirect-buffer control/read pointer/base/size registers, skip and context status registers, doorbell/status/watermark/doorbell-offset registers, CSA address registers, IB remaining/preempt/dummy registers, AQL/minor pointer update registers, and `MIDCMD_DATA0` through `MIDCMD_DATA8` plus `MIDCMD_CNTL`.

## Control Flow

There is no executable control flow in this header. Inclusion makes register constants available to code that performs SDMA MMIO accesses.

The logical flow follows the hardware register map:

1. Microcode, VM, VF, public/context register classification, MMHUB, power, clock, and global SDMA control/status offsets.
2. Cache, memory-translation, error, atomic, performance, and virtualization-related global offsets.
3. GFX SDMA queue-context offsets.
4. PAGE SDMA queue-context offsets.
5. RLC0 through RLC7 SDMA queue-context offsets, with each RLC block repeating the same register layout at a later offset range.

Runtime control flow lives in AMDGPU SDMA initialization, queue setup, interrupt, reset, VM, and scheduling code outside this file. That code selects a macro, combines it with the matching `_BASE_IDX`, and then reads or writes the hardware register through the driver register-access layer.

## Dependencies

This header depends only on the C preprocessor. It does not include other headers and does not define C types, functions, enums, storage, masks, shifts, or access helpers.

Practical consumers depend on AMDGPU register-access infrastructure that understands `mm...` offsets and `_BASE_IDX` selectors. Code that needs bitfield-level programming also needs the matching SDMA7 4.2.2 shift/mask definitions, because this file provides offsets only.

## Integration Points

- SDMA firmware load and validation paths can use `mmSDMA7_UCODE_ADDR`, `mmSDMA7_UCODE_DATA`, and `mmSDMA7_UCODE_CHECKSUM`.
- SDMA VM and memory-translation paths integrate through `mmSDMA7_VM_CNTL`, `mmSDMA7_VM_CTX_*`, `mmSDMA7_MMHUB_CNTL`, `mmSDMA7_GB_ADDR_CONFIG`, `mmSDMA7_UTCL1_*`, and physical-address/error-log registers.
- Power-management and reset paths integrate through `mmSDMA7_POWER_CNTL`, `mmSDMA7_POWER_CNTL_IDLE`, `mmSDMA7_CLK_CTRL`, `mmSDMA7_CNTL`, `mmSDMA7_FREEZE`, and virtualization reset/VF enable registers.
- Queue setup and scheduling paths use the GFX, PAGE, and RLC register families for ring-buffer base, read/write pointers, write-pointer polling, indirect buffers, doorbells, preemption, AQL, and mid-command state.
- Diagnostics and performance paths use status registers, EDC counters, GPU IOV violation logs, performance monitor/counter registers, doorbell logs, watermarks, and context status registers.
- The repeated RLC0-RLC7 blocks provide the integration surface for multiple RLC-backed SDMA contexts; code generators and table-driven driver code can exploit the regular spacing but still need the explicit macros for ASIC-specific naming.

## Risks

- This file is generated hardware ABI data. A wrong offset or base index can compile cleanly while directing MMIO access to the wrong register.
- The queue blocks are large and repetitive. It is easy for driver code or scripts to mix GFX, PAGE, and RLC namespaces, or to mix low/high halves of base addresses, read pointers, write pointers, CSA addresses, and polling addresses.
- The register layout has deliberate gaps between some groups, such as global offsets, queue status areas, and mid-command data ranges. Consumers should not infer that every offset between the first and last macro is valid.
- The header exposes offsets only. It does not encode register width, read/write permissions, side effects, reset values, bit masks, ordering rules, or required firmware sequencing.
- All `_BASE_IDX` values are `1` here. That is simple for this address block, but it can become a porting hazard if code assumes the same base index for neighboring SDMA generations or different ASIC register windows without checking their headers.
- ASIC version specificity matters: using this SDMA7 4.2.2 map for a different SDMA generation or instance could silently program incompatible queue, VM, or power registers.

## Test/Build Signals

- Compile coverage validates the include guard and only the macro names that built driver code actually references.
- There are no unit tests, assertions, or generated self-checks in this header.
- Static validation can check that each `mmSDMA7_...` offset macro has a matching `_BASE_IDX`, that the base index remains consistent with the single address block, and that repeated GFX/PAGE/RLC queue families preserve expected ordering.
- Runtime validation requires AMDGPU build and hardware or register-accurate simulator coverage for SDMA firmware load, global SDMA initialization, VM behavior, queue ring setup, doorbell and pointer updates, preemption, error/status reporting, and performance counter access on SDMA7 4.2.2 hardware.
