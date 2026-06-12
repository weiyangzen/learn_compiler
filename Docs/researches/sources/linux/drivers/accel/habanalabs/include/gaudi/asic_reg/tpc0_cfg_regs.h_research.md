# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc0_cfg_regs.h

## Purpose
This auto-generated header assigns MMIO offsets for the `TPC0_CFG` register block on Gaudi. It is the address map counterpart to `tpc0_cfg_masks.h`: every `mmTPC0_CFG_*` macro names a concrete register address, while the mask header defines the per-register field encodings. The map contains two large, similarly shaped banks: a direct `KERNEL_*` configuration bank starting at `0xE06400` and a `QM_*` mirror starting at `0xE06A00`.

## Important APIs/Data Structures
The API is the set of `mmTPC0_CFG_*` address macros. Important register families are:

- `mmTPC0_CFG_KERNEL_TENSOR_<0..15>_*`: 16 tensor descriptors in the direct kernel bank.
- `mmTPC0_CFG_QM_TENSOR_<0..15>_*`: the same 16-descriptor layout in the QM mirror.
- Per tensor descriptor:
  - `BASE_ADDR_LOW`
  - `BASE_ADDR_HIGH`
  - `PADDING_VALUE`
  - `TENSOR_CONFIG`
  - `DIM_0..4_SIZE`
  - `DIM_0..4_STRIDE`
- Kernel-global direct-bank registers:
  - `mmTPC0_CFG_KERNEL_SYNC_OBJECT_MESSAGE`
  - `mmTPC0_CFG_KERNEL_SYNC_OBJECT_ADDR`
  - `mmTPC0_CFG_KERNEL_KERNEL_BASE_ADDRESS_LOW/HIGH`
  - `mmTPC0_CFG_KERNEL_TID_BASE_DIM_0..4`
  - `mmTPC0_CFG_KERNEL_TID_SIZE_DIM_0..4`
  - `mmTPC0_CFG_KERNEL_KERNEL_CONFIG`
  - `mmTPC0_CFG_KERNEL_KERNEL_ID`
  - `mmTPC0_CFG_KERNEL_SRF_0..31`
- QM-mirror equivalents:
  - `mmTPC0_CFG_QM_SYNC_OBJECT_MESSAGE`
  - `mmTPC0_CFG_QM_SYNC_OBJECT_ADDR`
  - `mmTPC0_CFG_QM_KERNEL_BASE_ADDRESS_LOW/HIGH`
  - `mmTPC0_CFG_QM_TID_BASE_DIM_0..4`
  - `mmTPC0_CFG_QM_TID_SIZE_DIM_0..4`
  - `mmTPC0_CFG_QM_KERNEL_CONFIG`
  - `mmTPC0_CFG_QM_KERNEL_ID`
  - `mmTPC0_CFG_QM_SRF_0..31`

The register naming itself is the data structure: indexing and suffix patterns encode the shape of the programmable state.

## Control Flow
There is no runtime logic in the header, but the address ordering reveals the intended programming flow:

1. Walk a contiguous tensor-descriptor bank for tensors 0 through 15.
2. After tensor setup, write synchronization, kernel base-address, thread-index, and kernel-config registers.
3. Load the 32 SRF registers.
4. Repeat the same conceptual sequence against the QM mirror when dispatch is mediated through queue manager state instead of the direct bank.

The map is laid out linearly enough that low-level code could iterate over indexed families instead of issuing each write through unrelated constants.

## Dependencies
- Depends on `tpc0_cfg_masks.h` for the bitfield definitions needed to populate nontrivial registers such as `TENSOR_CONFIG`, `SYNC_OBJECT_MESSAGE`, and `KERNEL_CONFIG`.
- Depends on external MMIO helpers or register-write code to make use of these offsets; no accessors are defined locally.
- Depends on the generator maintaining consistency between the direct `KERNEL_*` bank and the `QM_*` mirror.

## Integration Points
- Integrates directly with MMIO write/read paths that target the Gaudi TPC0 configuration aperture.
- The duplicated `KERNEL_*` and `QM_*` banks imply two integration modes:
  - direct programming of TPC0 state
  - queue-manager-visible programming of the same state
- The `SYNC_OBJECT_*` and `KERNEL_ID` registers form natural handoff points to surrounding dispatch, completion, and identification logic.
- The presence of 32 SRF registers and 5 thread-index dimensions shows that this block is responsible for nearly all per-dispatch execution context, not just tensor addresses.

## Risks
- Address-family confusion is a real hazard because direct and QM-mirror names differ only by the `KERNEL` versus `QM` segment.
- The file is long and highly patterned, so copy/paste or generator mistakes would be hard to notice manually without systematic checks.
- Any consumer that assumes fewer than 16 tensors, fewer than 5 dimensions, or fewer than 32 SRFs will underprogram the execution context.
- Because this file is address-only, using it without the paired masks file invites magic-number writes and semantic drift.

## Test/Build Signals
- Build signal: the header should compile anywhere macro definitions are valid; there are no types or functions to instantiate.
- Structural signal: the contiguous offset progression within each tensor family and the mirrored jump from `KERNEL_*` to `QM_*` provides a sanity check for generator output.
- Runtime validation would require exercising code that writes these addresses and then confirming hardware behavior; this file alone provides no self-test hooks.
