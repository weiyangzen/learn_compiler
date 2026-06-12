# Research: sources/linux/drivers/gpu/drm/radeon/sid.h

## Purpose

`sid.h` is the Southern Islands Radeon register and packet-definition header. It gives SI-family driver code symbolic names for hardware limits, MMIO registers, indirect SMC/CG/PCIe registers, bit fields, PM4 packet builders, async DMA packets, and multimedia clock/control registers used across initialization, command submission, interrupts, display, memory, power management, UVD, and VCE paths.

## Important APIs/Data Structures

- Hardware topology constants describe SI maximum shader resources, pipes, backends, SIMDs, TCCs, LDS entries, and chip-specific golden `GB_ADDR_CONFIG` values.
- Register macros cover SMC indirect access, SPLL/UPLL/VCE PLL programming, thermal/fan controls, power-management registers, VM contexts and faults, memory controller timing, interrupt rings, display hotplug/vblank/audio, GRBM/CP/RLC graphics control, tiling, DMA, UVD, and VCE.
- Field helper macros such as `SPLL_REF_DIV(x)`, `DIG_THERM_INTH(x)`, `PAGE_TABLE_DEPTH(x)`, `BACKEND_DISABLE(x)`, and `NUM_PIPES(x)` encode values into register bit positions with matching masks and shifts.
- `PACKET0`, `PACKET2`, `PACKET3`, `PACKET3_COMPUTE`, `DMA_PACKET`, `DMA_IB_PACKET`, and `DMA_PTE_PDE_PACKET` are command-header builders used by ring emission code.
- Packet opcode macros enumerate PM4 type-3 operations such as draws, indirect buffers, CP DMA, waits, events, context/shader/config register loads, cache sync, and clear-state operations.

## Control Flow

This header has no runtime control flow of its own. Its definitions are consumed by SI code that writes registers or emits packets in strict hardware sequences: initialize clocks and power controls, configure VM tables and interrupts, start CP/DMA/UVD/VCE rings, handle display events, and emit PM4 packets. The macro layout implies control boundaries between direct MMIO registers, indexed PCIe/PIF spaces, SMC indirect spaces, command processor packet streams, and DMA packet streams.

## Dependencies

`sid.h` depends on packet type constants such as `RADEON_PACKET_TYPE0`, `RADEON_PACKET_TYPE3`, and bit helper `REG_SET` being available to users through the Radeon headers that include it. It is otherwise a standalone hardware map. The definitions align with driver helpers that perform MMIO reads/writes, indirect indexed access, ring writes, and firmware block setup.

## Integration Points

- SI ASIC setup code uses topology and `GB_ADDR_CONFIG` fields to derive tiling, backend, and shader configuration.
- VM and memory-management code uses `VM_*`, `MC_VM_*`, and TLB/cache invalidation fields.
- Interrupt code uses IH, SRBM, display interrupt, hotplug, vblank, page-flip, and CP interrupt definitions.
- Command submission and ring code uses PM4 and DMA packet builders and opcodes.
- Power, thermal, UVD, and VCE code uses clock, PLL, thermal, UVD, VCE, and RLC power-gating registers.

## Risks

- Register offsets and bit encodings are ABI-level hardware contracts; a wrong value can hang the GPU or corrupt command streams.
- Several names are duplicated or overlap by hardware design, so users must know the target register space and access method.
- Packet length fields are encoded as raw counts; callers must supply hardware-specific packet sizes.
- Because this is a broad shared header, changing a macro can create regressions far from the edited section.

## Test/Build Signals

- Compile coverage catches missing names and syntax errors in packet/register macro users.
- Runtime validation comes indirectly from SI boot, ring tests, VM fault handling, interrupt delivery, UVD/VCE firmware startup, and DPM/thermal behavior.
- GPU hangs, bad page faults, missing interrupts, or firmware startup timeouts are strong signals that a register or packet definition used from this header is wrong.
