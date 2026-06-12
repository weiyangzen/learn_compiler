# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_3_0_offset.h

## Purpose

`vcn_5_3_0_offset.h` is a generated-style AMDGPU VCN 5.3.0 register offset header. It assigns symbolic names to register offsets for the Video Core Next block and related UVD-compatible subblocks. The file contains no executable C logic; its purpose is to let driver code refer to VCN hardware registers by stable macro names rather than hard-coded numeric offsets.

The header separates offsets into annotated address blocks. Two early blocks expose indirect register names with the `ix` prefix, while the remaining blocks expose direct MMIO-style register names with the `reg` prefix plus companion `_BASE_IDX` macros. The declared register space covers power gating, clock gating, firmware and interrupt handshakes, ring buffers, JPEG paths, LMI/SLMI memory interfaces, MES/UMSCH scheduling, compression, and virtualization or aperture configuration.

## Important APIs/Data Structures

This file's only API surface is preprocessor macros:

- Header guard: `_vcn_5_3_0_OFFSET_HEADER`.
- Indirect offset macros: `ixUVD_*`, including `ixUVD_CGC_*`, `ixUVD_SW_SCRATCH_*`, LMI CRC registers, and MEMCHECK interrupt registers.
- Direct register offset macros: `regUVD_*`, `regVCN_*`, `regJPEG_*`, `regJRBC_*`, `regJMI_*`, and related subblock aliases.
- Base-index companion macros: most `reg*` definitions are followed by `<register>_BASE_IDX`, set to `1`, indicating which register base table entry should be used by generated register access helpers.

The address-block layout is the main data model:

- `uvdctxind`, base `0x0`: clock-gating controls, context scratch registers, and interrupt semaphore control.
- `lmi_adp_indirect`, base `0x0`: indirect LMI CRC, byte-swap, and MEMCHECK interrupt offsets.
- `uvd_uvd_pg_dec`, base `0x1f800`: power-gating and DPG controls, scratch registers, firmware/version/status, doorbell controls, and ring-buffer read/write pointer registers.
- `uvd_uvddec`, base `0x1fc00`: top-level UVD/VCN decode registers, clock-gating aliases, interrupt enables/status/acks, firmware mailboxes, ring-buffer base/size registers, decode picture parameters, and status/error controls.
- `uvd_vcn_cdefe_cdefe_broadcast_dec0`, base `0x1fc00`: broadcast CDEFE control/status registers.
- `uvd_ecpudec`, base `0x1ff00`: ECPU control, status, clock, trap, and cache/barrier-oriented registers.
- `uvd_lmi_adpdec`, base `0x20290`: LMI control, cache, VMID, swap, clean, address, and status registers.
- `uvd_uvd_dct_decoder_rbc_0_uvd_jrbc_dec`, `uvd_uvd_dct_decoder_rbc_1_uvd_jrbc_dec`, and `uvd_uvd_dct_decoder_rbc_2_uvd_jrbc_dec`: JRBC ring-buffer control windows at bases `0x20b00`, `0x20c00`, and `0x21200`.
- JPEG/JMI blocks from `0x20f00` through `0x21480`: JPEG ring and memory-interface controls, common JPEG controls, and SCLK-domain status.
- `uvd_vcn_umsch_dec`, base `0x21500`: UMSCH doorbell, ring, VMID, context, and control registers.
- `uvd_vcn_cprs64dec`, base `0x21640`: compression/MES configuration, queue, doorbell, interrupt, and data-cache aperture registers.
- `uvd_vcn_hypdec`, base `0x21a00`: MES instruction/data base and bounds registers, including aliased `MIBASE`/`MDBASE` names.
- `uvd_slmi_adpdec`, base `0x21c00`: MMSCH non-cacheable BAR windows, VMID, LMI status, and active function ID registers.

Several macros are intentional aliases: for example, many `*_SUVD_CGC_GATE`, `*_SUVD_CGC_GATE2`, and `*_SUVD_CGC_CTRL` symbols share the same offset in the decode block, and MES base registers have both IC/DC and MI/MD names at the same offsets. Consumers must treat these as alternate symbolic views of the same hardware location, not duplicate storage.

## Control Flow

There is no runtime control flow in this header. At compile time, include guards prevent multiple inclusion, then the preprocessor exposes numeric constants to whichever driver files include the header.

The practical control flow appears in consuming code: register-access helpers combine a `reg*` macro with its `_BASE_IDX` macro, or use `ix*` offsets through an indirect-index/data access path. Initialization, power-management, firmware boot, interrupt handling, and ring setup code can then sequence reads and writes using these names. Because this file only declares offsets, all ordering constraints, polling loops, timeouts, and error recovery live in consumers.

## Dependencies

The header has no C includes and no type dependencies. Its dependency is architectural: the macro values must match the VCN 5.3.0 hardware register map used by the AMDGPU driver and firmware.

The `_BASE_IDX` values imply dependency on AMDGPU register-access infrastructure that maps base index `1` to the relevant VCN MMIO aperture. The `ix*` blocks imply dependency on indirect register access mechanisms for UVD context and LMI adapter registers. Bitfield meanings are not defined here; consumers need matching mask/shift headers or hardware documentation when modifying individual fields.

## Integration Points

This header integrates with AMDGPU VCN support wherever VCN 5.3.0 register offsets are selected for a device. Main integration surfaces include:

- Register read/write macros or functions that accept `reg*` offsets and `_BASE_IDX` base selectors.
- Indirect register read/write helpers for `ixUVD_*` offsets.
- VCN firmware bring-up paths using firmware message, version, scratch, VCPU cache, and reset/control registers.
- Ring-buffer setup and scheduling paths using RB base, size, read pointer, write pointer, doorbell, context, VMID, and arbiter registers.
- Interrupt paths using VCPU, SUVD, encoder VCPU, system, MEMCHECK, MES, and UMSCH interrupt enable/status/ack macros.
- Power and clock management using `UVD_POWER_STATUS`, DLDO, DPG, CGC, SCLK, VCLK, and DCLK register names.
- Virtualization and GPU IOV paths using active function ID, mailbox, GPUIOV status, VMID, and aperture-register definitions.
- JPEG and memory-interface paths using JPEG/JMI/JRBC blocks, LMI address/BAR/cache controls, and SLMI MMSCH windows.

## Risks

The highest risk is offset drift. If any macro value differs from the hardware register map for VCN 5.3.0, the driver can read or write the wrong register, which may break firmware boot, ring scheduling, power management, virtualization isolation, interrupt handling, or memory-interface setup.

Alias-heavy regions require care. Shared offsets with multiple symbolic names are useful for subblock-specific readability, but they can hide that two names touch the same register. Changes made by regenerating or hand-editing one alias but not its peers would create misleading source even if the numeric values still compile.

The file does not encode bit widths, masks, access permissions, reset values, side effects, or required write ordering. A consumer can compile while still using an offset in the wrong access path, with the wrong base index, or with an incompatible bitfield definition from another ASIC generation.

The distinction between `ix*` indirect offsets and `reg*` direct offsets is important. Passing an indirect offset to direct MMIO helpers, or using a direct register through an indirect index/data pair, would likely access an unrelated location.

## Test/Build Signals

Useful build signals are compile coverage of AMDGPU configurations that include VCN 5.3.0 support and treat all referenced macros as defined. Because this header contains only `#define` constants, ordinary compilation mainly validates spelling, include paths, header-guard behavior, and availability of base-index macros.

Runtime validation needs hardware or simulator coverage. Strong signals include successful VCN firmware load, ring initialization, command submission through decode/JPEG paths, interrupt delivery and acknowledgement, power-gating transitions, suspend/resume, SR-IOV or GPU IOV exercises where applicable, and absence of register-access faults or timeout logs around VCPU, UMSCH, MES, LMI, and JPEG blocks.

For source-level checks, compare this header against the authoritative generated register database for VCN 5.3.0 and against companion mask/shift headers for matching symbol families. Alias groups should be checked deliberately so shared offsets remain intentional and documented by naming rather than accidental duplication.
