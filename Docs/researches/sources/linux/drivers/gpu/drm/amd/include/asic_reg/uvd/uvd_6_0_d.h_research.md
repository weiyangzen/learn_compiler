# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_6_0_d.h

## Purpose

`uvd_6_0_d.h` defines the UVD 6.0 register and indirect-register addresses used by AMDGPU code. It maps symbolic names such as `mmUVD_GPCOM_VCPU_CMD` or `ixUVD_LMI_CACHE_CTRL` to numeric offsets, leaving field encoding to companion headers such as `uvd_6_0_sh_mask.h` and value vocabularies to `uvd_6_0_enum.h`.

The file contains 107 `#define` entries: 97 memory-mapped `mmUVD_*` register offsets, 9 indexed `ixUVD_*` offsets, and the include guard. It covers the main UVD command, ring-buffer, LMI, clock-gating, memory tiling, power-gating, and scratch/status registers for the UVD 6.0 block.

## Important APIs/Data Structures

The exported API is the register-address macro set:

- `mmUVD_*` macros identify direct memory-mapped register offsets, including semaphore registers, GP command/data registers, ring-buffer base/size/read/write pointers, LMI base-address registers, clock-gating controls, power status, VCPU cache controls, reset controls, and RBC status/control registers.
- `ixUVD_*` macros identify indexed internal registers such as `ixUVD_LMI_VMID_INTERNAL`, `ixUVD_LMI_CACHE_CTRL`, `ixUVD_LMI_SWAP_CNTL2`, `ixUVD_LMI_ADDR_EXT2`, `ixUVD_CGC_MEM_CTRL`, and `ixUVD_CGC_CTRL2`.
- Later address ranges include `mmUVD_PGFSM_*`, `mmUVD_MIF_*_ADDR_CONFIG`, `mmUVD_JPEG_ADDR_CONFIG`, and scratch registers such as `mmUVD_GP_SCRATCH8`, `mmUVD_GP_SCRATCH9`, and `mmUVD_GP_SCRATCH4`.

There are no C structs, arrays, or functions. The macros are the ABI between generated ASIC register metadata and the handwritten or generated AMDGPU register access code.

## Control Flow

This header has no executable control flow. It is a compile-time symbol table protected by the `UVD_6_0_D_H` include guard.

The implied driver flow is:

1. Select the UVD 6.0 ASIC path.
2. Use an `mmUVD_*` or `ixUVD_*` macro as the address component of a register access.
3. Use companion field mask/shift macros to build the 32-bit payload.
4. Execute the ordered hardware sequence in the caller, such as power-up, firmware boot, ring-buffer setup, command submission, or clock-gating changes.

## Dependencies

The file has no textual includes. Its correctness depends on the AMD UVD 6.0 register map and on consumers using the right access path for direct `mm*` registers versus indexed `ix*` registers.

It is tightly coupled to `uvd_6_0_sh_mask.h`, which describes fields for many of these addresses, and to `uvd_6_0_enum.h`, which supplies legal encoded values for firmware commands, tiling, surface formats, performance monitor modes, and power-control selectors.

## Integration Points

These offsets are used anywhere the driver needs to program UVD 6.0 hardware:

- firmware command submission through `mmUVD_GPCOM_VCPU_CMD`, `mmUVD_GPCOM_VCPU_DATA0`, and `mmUVD_GPCOM_VCPU_DATA1`;
- ring-buffer setup through `mmUVD_RB_BASE_*`, `mmUVD_RB_SIZE*`, `mmUVD_RB_RPTR*`, `mmUVD_RB_WPTR*`, and `mmUVD_RBC_*`;
- local memory and VCPU cache setup through `mmUVD_LMI_*` and `mmUVD_VCPU_CACHE_*`;
- power and clock management through `mmUVD_POWER_STATUS*`, `mmUVD_PGFSM_*`, `mmUVD_CGC_*`, and `ixUVD_CGC_*`;
- tiling and memory-interface programming through `mmUVD_UDEC_*`, `mmUVD_MIF_*`, and `mmUVD_JPEG_ADDR_CONFIG`.

The address names match the `UVD_*` field names in the shift/mask header after dropping the `mm` or `ix` prefix.

## Risks

Incorrect addresses are high-impact because the compiler cannot detect a wrong numeric offset. A typo can cause writes to the wrong hardware register, failed firmware boot, broken ring pointers, stuck decode jobs, missed interrupts, or unstable power-gating transitions.

The distinction between direct `mm` registers and indexed `ix` registers is important. Using an indexed offset through a direct MMIO path, or the reverse, may target the wrong register interface.

Version drift is another risk. UVD 6.0 addresses overlap conceptually with UVD 5.0 and UVD 7.0 headers, but the offsets and available registers are not interchangeable.

## Test/Build Signals

Compile-time signals are limited to include-guard and macro availability: AMDGPU code should compile wherever UVD 6.0 support is enabled. There are no unit-testable functions in this file.

Runtime signals are stronger: successful UVD 6.0 firmware load, ring-buffer initialization, interrupt delivery, decode submission, power status polling, and clean reset paths all indirectly validate that these offsets line up with the hardware register map.
