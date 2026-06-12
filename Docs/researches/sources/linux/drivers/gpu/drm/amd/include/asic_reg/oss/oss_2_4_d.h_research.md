# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/oss/oss_2_4_d.h

## Purpose

This header is the OSS 2.4 register address map for AMDGPU's generated ASIC register layer. It contains preprocessor constants named `mm...` that map symbolic register names to MMIO register offsets. The file does not implement behavior; it lets driver code refer to registers such as `mmIH_RB_CNTL`, `mmSRBM_STATUS`, `mmSDMA0_GFX_RB_CNTL`, and `mmHDP_XDP_D2H_FLUSH` without embedding raw numeric addresses.

The covered hardware blocks are interrupt handling (`IH`), semaphore/mailbox (`SEM`), system register bus manager (`SRBM`), SDMA engines and queues (`SDMA0`, `SDMA1`), host data path (`HDP`), and a small set of multimedia, command processor, and address/configuration registers.

## Important APIs/Data Structures

The public interface is a flat set of `#define` constants. There are no C functions, structs, or enums in this file. Important macro families include:

- `mmIH_VMID_0_LUT` through `mmIH_VMID_15_LUT`, plus `mmIH_RB_*`, `mmIH_CNTL`, `mmIH_STATUS`, and `mmIH_PERF*`, which identify interrupt handler VMID mappings, ring buffer pointers, writeback address registers, status, and performance counters.
- `mmSEM_*`, which identifies semaphore MC interface, mailbox client configuration, mailbox data/control, status, EDC, and miscellaneous control registers.
- `mmSRBM_*`, `mmSYS_GRBM_*`, and `mmSRBM_GFX_CNTL_*`, which identify SRBM control, status, reset, clock enable, debug, interrupt, firewall, virtual function, domain-address, and performance monitor registers.
- `mmSDMA0_*` and `mmSDMA1_*`, which identify two SDMA engines. Each engine has top-level control/status/firmware/perf registers and repeated queue register sets for `GFX`, `RLC0`, and `RLC1` rings.
- `mmHDP_*` and `mmHDP_XDP_*`, which identify host data path registers, non-surface window state, memory IO accessors, direct-to-HDP flush/status lanes, peer-to-peer BAR/mailbox setup, and debug/status controls.

These address macros are designed to be paired with field constants from `oss_2_4_sh_mask.h` and value enums from `oss_2_4_enum.h`.

## Control Flow

There is no runtime control flow. The compile-time flow is:

1. A driver translation unit includes this generated header, usually together with matching shift/mask and enum headers for the same IP version.
2. Register access helpers, for example the AMDGPU register read/write macros in surrounding driver code, consume `mm...` symbols as offsets.
3. The compiler substitutes the numeric offsets directly into register access code.

Operationally, driver routines use these constants in sequences such as configuring an IH ring buffer, checking SRBM busy bits, resetting hardware blocks, loading SDMA microcode, programming SDMA ring base/pointer registers, and flushing HDP/XDP paths. Those sequences live outside this header.

## Dependencies

This header has only a conventional include guard, `OSS_2_4_D_H`. It does not include other headers and has no type dependencies.

Practical dependencies are version and naming contracts:

- The offsets must match the OSS 2.4 hardware register specification.
- Consumers must combine the correct `oss_2_4_d.h`, `oss_2_4_sh_mask.h`, and `oss_2_4_enum.h` generation set.
- Access code must understand whether an `mm...` value is used through direct MMIO, indexed registers, or a higher-level AMDGPU macro that applies address-space transformations.

## Integration Points

The file integrates with AMDGPU's low-level register programming layer. Common integration points are:

- Interrupt setup and service logic that programs `IH_RB_*`, `IH_CNTL`, `IH_VMID_*_LUT`, and reads `IH_STATUS`.
- Reset, clock-gating, virtualization, and debug paths that read or write `SRBM_*` registers.
- SDMA initialization and ring management that programs `SDMA0_*` and `SDMA1_*` control, firmware, ring, indirect buffer, doorbell, preemption, and context-status registers.
- HDP flush and host-memory visibility paths that access `HDP_*` and `HDP_XDP_*` registers.
- Diagnostics and performance tooling that pairs `*_PERFMON_CNTL` and `*_PERFCOUNTER*` registers with selection enums from the enum header.

## Risks

The main risk is silent hardware misprogramming. A wrong offset can write the wrong register, often with symptoms far from the write site, such as hangs, failed interrupts, lost SDMA work, or broken CPU/GPU memory visibility.

Additional risks include:

- Mixing OSS 2.4 offsets with shift/mask definitions from another IP version.
- Treating repeated SDMA0 and SDMA1 queue registers as interchangeable without applying the correct engine base.
- Accidentally using reserved HDP XDP lane registers as functional registers.
- Assuming these offsets are byte addresses when the surrounding AMDGPU register macros may expect dword register indices.
- Manual edits to a generated file drifting from upstream register documentation.

## Test/Build Signals

This file is validated primarily by compilation of consumers: undefined macro or include-guard problems fail at build time. Semantic errors generally require hardware or emulator coverage.

Useful signals include:

- AMDGPU driver builds that include the OSS 2.4 register headers.
- Boot or module-load logs on hardware that uses this IP block.
- Interrupt ring bring-up and interrupt storm/overflow tests for `IH_*`.
- SDMA ring tests, firmware load checks, and copy/fill command tests for both `SDMA0` and `SDMA1`.
- Reset, clock-gating, and suspend/resume tests that exercise `SRBM_*`.
- HDP flush and CPU/GPU coherency tests that exercise `HDP_*` and `HDP_XDP_*`.
