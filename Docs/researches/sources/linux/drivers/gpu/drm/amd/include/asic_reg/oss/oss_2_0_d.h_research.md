# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/oss/oss_2_0_d.h

## Purpose

This header is the OSS 2.0 register address map for AMDGPU. It defines symbolic `mm*` and `ix*` register offsets for interrupt handling, semaphore/mailbox routing, SRBM control/debug/reset, secure/client indexed registers, XDMA master/slave channels, SDMA0/SDMA1 engines and their ring contexts, and HDP/HDP_XDP host-data-path registers.

Compared with the OSS 1.0 address header, this file is broader. It introduces explicit `SDMA0_*` and `SDMA1_*` register families, multiple GFX and RLC ring contexts per SDMA engine, XDMA master/slave pipe/channel aliases, and a larger IH/SEM/SRBM register surface.

## Important APIs/Data Structures

- `mmIH_*` constants describe interrupt-handler VMID LUTs, ring buffer control/base/read/write pointers, write-pointer writeback address registers, control/status, perf counters, and advanced fault control.
- `mmSEM_*` constants describe MC interface configuration, status, EDC, mailbox client routing, mailbox data/control, and implementation control bits.
- `mmSRBM_*` constants describe SRBM control, GFX context selection, status, CAM remap, soft reset, debug, interrupt, performance, and clock-enable registers.
- `ix*` constants preserve the indexed secure/client/key/session/seed/fuse register group also seen in OSS 1.0.
- `mmXDMA_*`, `mmMDMA_PIPE*_XDMA_*`, and `mmSDMA_CHANNEL*_XDMA_SLV_*` constants define XDMA master pipes and slave channels, including address, pitch, command, overflow/underflow, latency, nack, and performance registers.
- `mmSDMA0_*` and `mmSDMA1_*` constants define each SDMA engine's microcode, power, clock, control, status, perf, freeze/quantum, EDC, and per-context ring/IB registers for GFX, RLC0, and RLC1 queues.
- `mmHDP_*` and `mmHDP_XDP_*` constants define host path, nonsurface, MEMIO, peer-to-peer, mailbox, flush, debug, busy, sticky, and BAR high-address registers.
- The file defines macros only; it has no C functions, structs, enums, or executable logic.

## Control Flow

There is no runtime control flow. Compile-time inclusion is controlled by `OSS_2_0_D_H`. Driver code selects these constants according to ASIC generation and passes them to AMDGPU register access helpers.

Operationally, this header supports flows such as:

1. Program IH ring base/pointers and enable interrupt handling using `mmIH_*` addresses.
2. Configure SRBM/SRBM_GFX context and poll/reset hardware blocks using `mmSRBM_*` addresses.
3. Initialize SDMA0/SDMA1 microcode, rings, indirect buffers, doorbells, polling addresses, virtual-address behavior, and context state through `mmSDMA*` addresses.
4. Configure XDMA master/slave transfer paths and latency/nack accounting through `mmXDMA_*`, `mmMDMA_PIPE*`, and `mmSDMA_CHANNEL*` aliases.
5. Program HDP/HDP_XDP cache, MEMIO, peer-to-peer, and flush behavior using `mmHDP_*` and `mmHDP_XDP_*` addresses.

## Dependencies

- This header has no direct include dependencies.
- It depends on AMDGPU conventions for `mm` MMIO register indices and `ix` indexed register offsets.
- Correct subfield manipulation depends on `oss_2_0_sh_mask.h`.
- It is specific to OSS 2.0 hardware layouts. Shared register names with OSS 1.0 do not imply identical feature coverage or behavior.

## Integration Points

- IH integration includes VMID-to-PASID LUT programming, interrupt ring setup, write-pointer writeback, status polling, perf counters, and advanced-fault handling.
- SEM integration includes MC request configuration, EDC, mailbox client mapping, mailbox data/control, status, and control/chicken bits.
- SRBM integration includes soft reset sequencing, GFX context selection, read-error interrupt handling, ready/busy polling, clock-gating controls, CAM remapping, and performance counters.
- SDMA integration includes per-engine microcode load registers, clock/power controls, global status, GFX/RLC ring and IB base/pointer/size registers, doorbells, write-pointer polling addresses, context status/control, virtual address controls, APE1 windows, and watermarks.
- XDMA integration includes master pipe aliases for six pipes and slave channel aliases for six channels, allowing common pipe/channel-relative logic to use per-pipe symbolic names.
- HDP/HDP_XDP integration includes host path control, nonsurface layout, cache/flush operations, MEMIO access path, direct-to-HDP windows, peer-to-peer BAR/mailbox programming, debug, busy/sticky status, and high address bits.

## Risks

- Address constants are direct hardware contracts. A single bad offset can redirect a register write into unrelated hardware state.
- Many aliases intentionally point to the same offset pattern, such as generic XDMA names and pipe/channel-specific names. Refactors must preserve alias semantics and avoid deduplicating names that callers expect.
- SDMA0 and SDMA1 blocks are highly parallel and similarly named. Copy/paste mistakes between engine 0 and engine 1, or between GFX/RLC0/RLC1 contexts, can compile but target the wrong queue.
- This header overlaps with OSS 1.0 names while adding new families. Including the wrong generation header can produce subtle runtime faults rather than compile failures.
- Reserved and secure-client registers are addressable but not self-documenting. Their presence is not sufficient documentation for safe writes.

## Test/Build Signals

- Build signal: AMDGPU OSS 2.0-specific code compiles when it can resolve all expected `mm*` and `ix*` register names.
- Preprocessor signal: include guard `OSS_2_0_D_H` prevents duplicate macro definitions through repeated inclusion.
- Runtime signal: IH setup, SDMA0/SDMA1 microcode and ring initialization, XDMA transfer setup, SRBM reset/status handling, SEM mailbox operation, and HDP cache/MEMIO/P2P flows validate practical correctness.
- Regression signal: hardware hangs, missed interrupts, broken SDMA queues, failed XDMA transfers, or stuck SRBM busy bits are likely symptoms of bad register addresses or wrong generation selection.
- There are no local unit tests; verification is primarily compile-time macro resolution plus hardware bring-up and driver integration testing.
