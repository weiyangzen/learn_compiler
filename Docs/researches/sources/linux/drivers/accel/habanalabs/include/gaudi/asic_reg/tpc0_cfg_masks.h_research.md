# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc0_cfg_masks.h

## Purpose
This auto-generated header defines bit shifts and masks for the `TPC0_CFG` register block on Gaudi. It does not assign MMIO addresses; instead, it gives the field-level encoding needed to pack and unpack values written to the TPC configuration registers. The file covers two mirrored programming windows: a direct `KERNEL_*` window and a `QM_*` window that exposes the same kernel/tensor programming model through queue-manager-facing registers.

## Important APIs/Data Structures
The effective API is the macro namespace. The dominant families are:

- `TPC0_CFG_KERNEL_TENSOR_<n>_*` for 16 tensor descriptors, each with base address low/high, padding value, `TENSOR_CONFIG`, and five `(DIM_<d>_SIZE, DIM_<d>_STRIDE)` pairs.
- `TPC0_CFG_QM_TENSOR_<n>_*` for the same 16-descriptor shape in the QM mirror.
- `*_TENSOR_CONFIG_*` fields, which are the only dense multi-bit control fields for tensor descriptors:
  - `DATA_TYPE`
  - `VALID_DIM_MASK`
  - `LAST_DIM`
  - `RMW_SET`
  - `RMW_RESERV`
  - `RMW_OP`
- `*_SYNC_OBJECT_MESSAGE_*` and `*_SYNC_OBJECT_ADDR_*` for posting completion/synchronization operations.
- `*_KERNEL_BASE_ADDRESS_{LOW,HIGH}`, `*_TID_BASE_DIM_<d>`, `*_TID_SIZE_DIM_<d>`, `*_KERNEL_CONFIG_*`, `*_KERNEL_ID_*`, and `*_SRF_*` for kernel image selection, thread-index geometry, and scalar register file contents.

The header does not define C structs. The register layout is implied by macro naming and repeated index ranges.

## Control Flow
There is no executable control flow in the file, but the field layout implies the programming sequence expected by the hardware:

1. Program each tensor descriptor by writing addresses, padding, dimensional sizes/strides, and the packed `TENSOR_CONFIG` bits.
2. Program kernel-global state: kernel base address, thread-index base/size for dimensions 0 through 4, kernel configuration flags, kernel ID, and SRF values.
3. Optionally program a sync-object message and address so the TPC can signal completion or side effects.
4. Choose either the direct `KERNEL_*` register bank or the `QM_*` mirror, depending on which address block the caller is targeting.

The repeated bit layout across `KERNEL_*` and `QM_*` sections implies that higher-level code can reuse the same field-packing logic against either register address map.

## Dependencies
- Pairs directly with `tpc0_cfg_regs.h`, which supplies the MMIO offsets for every field family named here.
- Depends on inclusion by low-level MMIO code that composes register values with shift/mask macros. That consumer is not in scope here, but its existence is implied by the lack of inline functions or data structures.
- Depends on the hardware contract being stable, because the file is marked auto-generated and encodes raw ASIC register definitions.

## Integration Points
- Tensor configuration integrates with the `mmTPC0_CFG_KERNEL_TENSOR_*` and `mmTPC0_CFG_QM_TENSOR_*` address families from the paired regs header.
- `KERNEL_CONFIG` integrates kernel execution tuning knobs such as `SMALL_VLM`, `ASO_EVICT_L0`, `NUM_VALID_SRFS`, and read/write rate-limit reset tokens.
- `SYNC_OBJECT_MESSAGE` integrates the TPC configuration block with an external synchronization mechanism through `SO_WRITE_VALUE` and `SO_OPERATION`.
- The mirrored `QM_*` namespace suggests an integration boundary between direct TPC configuration and queue-manager-mediated dispatch.

## Risks
- Bitfield misuse is easy: `TENSOR_CONFIG` packs unrelated semantics into one word, so stale masks or shifted values would silently misprogram tensors.
- The five-dimension model is encoded only by naming convention. Callers must keep dimension ordering consistent across size and stride writes.
- The presence of both `KERNEL_*` and `QM_*` banks creates a risk of programming the wrong mirror or mixing address families during setup.
- `RMW_*` fields indicate read-modify-write semantics at the tensor level; using them incorrectly could change memory side effects rather than only tensor interpretation.
- Because the file is auto-generated, manual edits would be both fragile and likely overwritten by regeneration.

## Test/Build Signals
- Build signal: this header contributes only macros, so successful compilation mainly proves include-path correctness and macro name consistency with consumers.
- Test signal: there are no standalone tests in the file. Practical verification would come from code that writes the paired `*_regs.h` offsets and then observes correct TPC execution.
- Regression signal: the strongest static clue is whether both direct and QM mirror names remain structurally aligned; divergence would indicate generator or hardware-contract drift.
