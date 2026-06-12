# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/oss/oss_3_0_1_d.h

## Purpose

`oss_3_0_1_d.h` is a generated AMD GPU register-definition header for the OSS 3.0.1 block. It assigns symbolic names to 565 MMIO register offsets so driver code can refer to hardware registers by stable identifiers instead of raw hexadecimal addresses. The file contains no executable logic; its behavioral importance is that every macro value is part of the hardware-facing ABI used by the AMD DRM driver when programming interrupt handling, system register bus management, SDMA engines, host data path registers, virtualization controls, and performance counters.

## Important APIs and Data Structures

- Include guard: `OSS_3_0_1_D_H` prevents duplicate macro definitions in a translation unit.
- Register offset macros: every public interface in this file is a `#define` mapping an `mm...` register name to an offset, such as `mmIH_RB_CNTL`, `mmSRBM_STATUS`, `mmSDMA0_GFX_RB_CNTL`, `mmSDMA1_RLC1_MIDCMD_CNTL`, and `mmHDP_XDP_BUSY_STS`.
- IH register set: `mmIH_VMID_0_LUT` through `mmIH_VMID_15_LUT`, ring buffer pointers and bases, writeback address registers, status registers, DSM match registers, and performance counter registers.
- SEM register set: `mmSEM_MCIF_CONFIG`, performance counters, virtualization enable/reset/status registers, mailbox registers, EDC configuration, and chicken bits.
- SRBM/SYS register set: system register bus control, status, soft reset, clock enables, debug, interrupt, firewall, domain address, graphics-index selection, virtualization, and CAM registers.
- SDMA register sets: mirrored `mmSDMA0_*` and `mmSDMA1_*` definitions cover microcode access, power and clock control, VM context state, ATC/ATCL1 controls, performance counters, and three queue-context families per engine: `GFX`, `RLC0`, and `RLC1`.
- HDP/XDP register set: host data path control, nonsurface mappings, memory I/O proxy registers, virtual-function enable, direct-to-HDP/XDP flush paths, peer-to-peer mailbox/bar configuration, status, sticky/debug registers, and high address bits.

## Control Flow

There is no runtime control flow in this header. Preprocessor control flow is limited to the include guard. Driver control flow that includes this file will usually select an ASIC-specific register table, then pass these macros to register read/write helpers. The practical sequence implied by the macro groups is:

1. Configure cross-block routing and status through SRBM/SYS registers.
2. Configure IH ring buffer state and interrupt source handling through IH registers.
3. Configure SEM mailbox, virtualization, and semaphore/performance state where needed.
4. Configure SDMA engine global state, then per-queue ring/IB/doorbell/preemption state for SDMA0 and SDMA1.
5. Program or poll HDP/XDP registers for host-visible memory paths, flushes, peer-to-peer BARs, and debug/status checks.

## Dependencies

- This header depends only on the C preprocessor and does not include other headers.
- It is designed to be paired with related OSS 3.0.1 headers, especially the shift/mask header for field extraction and insertion, and the enum header for named encoded values.
- Consumers depend on external register-access infrastructure from the AMD DRM driver, such as MMIO read/write wrappers and ASIC selection code. Those helpers are not present in this file.
- The macro values depend on the OSS 3.0.1 hardware register map; changing them would alter the physical register addressed by downstream code.

## Integration Points

- AMDGPU initialization and bring-up code can use SRBM and SDMA registers to reset, clock, and configure hardware blocks.
- Interrupt handling code can use IH register offsets for ring buffer base, read/write pointer, writeback, enable/status, and performance instrumentation.
- Virtualization/SR-IOV paths can use `*_VF_ENABLE`, `*_ACTIVE_FCN_ID`, and `*_VIRT_RESET_REQ` registers across SEM, SRBM, SDMA, and HDP.
- DMA scheduler and ring code can use SDMA queue-context offsets for GFX/RLC rings, indirect buffers, doorbells, context status, preemption, and mid-command state.
- Host memory and flush paths can use HDP/XDP offsets for nonsurface aperture setup, memory I/O access, direct-to-HDP flush state, and peer-to-peer BAR/mailbox configuration.
- Debug and performance tooling can combine this file's offsets with enum selections and shift/mask definitions to read counters, select debug blocks, and decode status.

## Risks

- Register offsets are hardware contract values. A single incorrect constant can cause writes to the wrong block, leading to hangs, data corruption, failed reset paths, broken interrupts, or silent misconfiguration.
- The SDMA0 and SDMA1 macro families are intentionally repetitive but offset by engine. Manual edits risk copy/paste drift between mirrored registers.
- Some offsets are sparse or live in different ranges, such as SRBM performance registers at `0x7c00`, SDMA performance registers at `0x9000`/`0x9010`, and CAM/domain registers in high ranges. Assuming contiguous ranges would be unsafe.
- Names ending in `_RSVD_*`, `_DUMMY_REG`, or debug-specific names may be tempting to ignore, but they still document address occupancy or hardware debug hooks.
- This file does not describe bit fields. Using these offsets without the matching shift/mask definitions can lead to unsafe full-register writes.

## Test and Build Signals

- Build signal: any C file including this header should compile without extra dependencies because it contains only guarded macro definitions.
- Static validation signal: macro names should remain unique and each definition should expand to a numeric constant. A preprocessor or simple `rg '^#define '` count can detect accidental deletions.
- Hardware validation signal: successful AMDGPU probe, interrupt ring initialization, SDMA ring tests, reset handling, virtualization setup, and HDP flush paths on OSS 3.0.1 hardware indicate that the offsets still match the ASIC.
- Regression signal: failures in interrupt delivery, SDMA queue bring-up, ring pointer updates, doorbell handling, or HDP flush/status polling would be plausible symptoms of bad values in this header.
