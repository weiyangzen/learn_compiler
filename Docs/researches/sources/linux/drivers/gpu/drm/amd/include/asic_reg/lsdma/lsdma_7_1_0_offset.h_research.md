# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/lsdma/lsdma_7_1_0_offset.h

## Purpose

This header defines the LSDMA 7.1.0 register offsets for the PIO programming interface. It is a generated hardware address map, not runtime logic. Consumers use these `reg*` constants to address source, destination, command, control, fill-data, and status registers for a PIO-driven LSDMA transfer path.

## Important APIs/data structures

The exported API is a small set of macros:

- `regLSDMA_PIO_SRC_ADDR_LO` and `regLSDMA_PIO_SRC_ADDR_HI` for the 64-bit source address.
- `regLSDMA_PIO_DST_ADDR_LO` and `regLSDMA_PIO_DST_ADDR_HI` for the 64-bit destination address.
- `regLSDMA_PIO_COMMAND` for transfer count and command flags.
- `regLSDMA_PIO_CONSTFILL_DATA` for constant-fill payload data.
- `regLSDMA_PIO_CONTROL` for VMID, source/destination address-space, snoop, reuse, and compression attributes.
- `regLSDMA_PIO_STATUS` for command FIFO, processing, error, FIFO, and idle state.

Every register also has a matching `*_BASE_IDX` macro set to `0`, indicating the register base index expected by AMDGPU register-access helpers.

## Control flow

The file has no executable control flow. The hardware programming sequence implied by the offset table is:

1. Write source and destination low/high address registers.
2. Optionally write `LSDMA_PIO_CONSTFILL_DATA` for constant-fill operations.
3. Write `LSDMA_PIO_CONTROL` to select VMID and memory attributes.
4. Write `LSDMA_PIO_COMMAND` to submit the transfer count and command flags.
5. Poll or read `LSDMA_PIO_STATUS` for in-flight commands, idle state, FIFO state, and error bits.

The offsets are contiguous from `0x0080` through `0x0086`, with status at `0x008a`; that gap means consumers must use the named macros rather than assuming all PIO registers are packed without holes.

## Dependencies

The only local dependency is the include guard `_lsdma_7_1_0_OFFSET_HEADER`. The macros are meant to be paired with `lsdma_7_1_0_sh_mask.h`, which defines each register field's mask and shift. They also depend on AMDGPU register I/O helpers that combine `reg*` offsets with `*_BASE_IDX`.

## Integration points

This file integrates with code that directly programs LSDMA 7.1.0 PIO operations. It supplies register addresses while the companion `sh_mask` file supplies bit layouts. The scope is narrower than the LSDMA 7.0.0 mask header in this work item: only PIO registers are represented here, not ring-buffer queues, microcode, UTCL1, interrupts, or broader engine status registers.

## Risks

Using these offsets with another LSDMA IP version can direct writes to the wrong hardware registers. The status offset at `0x008a` is separated from the control block, so loop-based register programming should not infer offsets mechanically. Because all base indices are `0`, consumers that target multi-instance hardware must get instance selection from the surrounding register-access path, not from these macros.

The header provides no validation of transfer size, address alignment, VMID, or memory attributes. Those constraints must be enforced by higher-level driver code using the field masks in the companion header.

## Test/build signals

The direct build signal is successful compilation of AMDGPU code that includes this header. Runtime validation requires PIO transfer tests on LSDMA 7.1.0 hardware: basic copy, constant fill, status polling, FIFO behavior, and error reporting. Static review should verify that the offsets match the generated register database and align with field definitions in `lsdma_7_1_0_sh_mask.h`.
