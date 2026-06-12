# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma5/sdma5_4_2_2_offset.h

## Purpose

This header defines the register offset table for the `sdma5_sdma5dec` address block of AMD SDMA 5.4.2.2 hardware. The comment identifies the block base address as `0x7b000`; every `mmSDMA5_*` macro in the file is a register offset within that block, and every paired `mmSDMA5_*_BASE_IDX` macro is the address-space/base-index selector used by the AMDGPU register-access layer.

The file is a generated-style hardware contract rather than executable driver logic. It lets SDMA driver code refer to named registers such as `mmSDMA5_UCODE_ADDR`, `mmSDMA5_CNTL`, `mmSDMA5_GFX_RB_CNTL`, or `mmSDMA5_RLC7_MIDCMD_CNTL` without embedding raw offsets at call sites.

## Important APIs and Data Structures

There are no functions, structs, enums, or runtime data structures. The public interface is a large set of preprocessor constants guarded by `_sdma5_4_2_2_OFFSET_HEADER`.

The macro pattern is consistent:

- `mmSDMA5_<REGISTER>` expands to a hexadecimal register offset, for example `mmSDMA5_UCODE_ADDR` is `0x0000`.
- `mmSDMA5_<REGISTER>_BASE_IDX` expands to `1` for every register in this file.

The offset names fall into several functional groups:

- Global SDMA engine control and identity: microcode upload registers, VM context registers, virtualization controls, clock/power controls, status registers, EDC/error counters, atomic controls, UTCL1 controls, performance counters, and GPU IOV violation logs.
- GFX SDMA queue context: `mmSDMA5_GFX_*` registers cover ring buffer base/read/write pointers, indirect buffer state, doorbells, context status, preemption, AQL, minor pointer updates, and mid-command save/restore registers.
- PAGE SDMA queue context: `mmSDMA5_PAGE_*` mirrors the GFX queue layout for paging operations.
- RLC SDMA queue contexts: `mmSDMA5_RLC0_*` through `mmSDMA5_RLC7_*` repeat the same queue register layout for eight RLC contexts.

The repeated queue-context layout includes ring buffer control/base/pointers, read-pointer backing addresses, IB control and base/size registers, skip/context/doorbell/status registers, CSA addresses, preemption registers, poll-address registers, AQL control, minor pointer update, and `MIDCMD_DATA0` through `MIDCMD_DATA8` plus `MIDCMD_CNTL`.

## Control Flow

This header has no runtime control flow. Compilation sees only conditional inclusion via the include guard and a sequence of `#define` directives.

The effective hardware-control flow appears in consumers: driver code includes this header, passes the register macros into AMDGPU register read/write helpers, and those helpers combine the selected base index with the offset to access memory-mapped or indexed GPU registers. Sequencing constraints such as programming microcode, enabling rings, updating write pointers, handling doorbells, or issuing preemption are imposed by hardware and by consumer driver code, not by this file.

## Dependencies

The file depends only on the C preprocessor and has no local includes. It is expected to be included by AMDGPU SDMA register headers or implementation files that understand the `mm*` and `*_BASE_IDX` naming convention.

The constants implicitly depend on the SDMA 5.4.2.2 hardware specification and on the surrounding AMDGPU register-access infrastructure that interprets base index `1` correctly. Bitfield meanings are not defined here; they are usually supplied by companion mask/shift headers for the same IP block.

## Integration Points

Primary integration is with AMDGPU SDMA setup, reset, queue, VM, interrupt/error, and debug paths that need stable symbolic register names. Typical consumers use these offsets with register access macros or generated register tables, allowing code to target the SDMA5 instance without spelling raw offsets.

The queue groups are integration points for multiple AMDGPU subsystems:

- Firmware loading and engine initialization use `UCODE_*`, `CNTL`, `STATUS*`, clock, power, and version/id registers.
- VM and memory-management paths use `VM_*`, `MMHUB_CNTL`, UTCL1, physical address, and error-log registers.
- Command submission and scheduling use GFX, PAGE, and RLC ring/IB/doorbell/context registers.
- Virtualization and SR-IOV paths use VF enable, active function id, virtual reset, public/context register type, and GPU IOV violation log registers.
- Diagnostics and profiling use status, EDC, F32, perfmonitor, perfcounter, checksum, and dummy/public registers.

Because all offsets in this file are prefixed with `SDMA5`, consumers must include the header variant that matches the selected ASIC/IP revision. Mixing this table with another SDMA IP version would compile but may address the wrong hardware registers.

## Risks

The main risk is silent hardware misprogramming. These macros are raw register offsets, so an incorrect value, wrong base index, or wrong header selected for an ASIC can lead to writes to unintended registers, broken DMA rings, hangs, failed firmware load, invalid VM behavior, or difficult-to-debug GPU resets.

The repeated queue layouts are regular but not generated at compile time; copy or regeneration errors could affect only one queue group and remain hard to notice in review. The gaps between offsets are also meaningful because they reflect the hardware address map, so consumers must not infer dense arrays unless the hardware contract explicitly allows it.

The file does not describe bit fields, access permissions, reset values, or ordering requirements. Code that uses the offsets must pair them with the correct mask/shift definitions and hardware sequencing rules from adjacent headers and SDMA driver implementation.

## Test and Build Signals

A basic build signal is successful preprocessing and compilation of AMDGPU code that includes this header. Since the file contains only macros, there are no unit-testable runtime paths inside it.

Useful validation signals come from consumers:

- Kernel build coverage for AMDGPU configurations that include SDMA 5.4.2.2 support.
- Static checks that every `mmSDMA5_*` register has a matching `mmSDMA5_*_BASE_IDX` entry and that all base indices remain consistent.
- Hardware or emulator smoke tests that load SDMA firmware, initialize GFX/PAGE/RLC rings, submit DMA work, handle doorbells, and observe expected ring pointer/status updates.
- Suspend/resume, reset, preemption, VM fault, and SR-IOV tests, because those paths exercise many of the less common global and queue-context registers.

