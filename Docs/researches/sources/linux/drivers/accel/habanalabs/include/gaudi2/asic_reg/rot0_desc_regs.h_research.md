# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/rot0_desc_regs.h

## Purpose
This auto-generated header defines the descriptor programming registers for the first Gaudi2 rotator engine (`ROT0_DESC`). The register names show that software submits one image-processing job by writing source/destination addresses, geometry, transform coefficients, padding behavior, mesh data, and completion signaling parameters.

## Important APIs/data structures
The file exports only register-address macros. The register groups imply a descriptor layout:
- Job identity and addressing: `CONTEXT_ID`, input/output start address low/high pairs, completion message address/data/AWUSER, `CID_OFFSET`, `PUSH_DESC`.
- Core transform configuration: `CFG`, `SIN_D`, `COS_D`, affine coefficient sets `A0..D2`, `INV_PROC_SIZE_M_1`, `CTRL_CFG`, `PREC_SHIFT`, `MAX_VAL`.
- Image geometry: `IN_IMG`, `IN_STRIDE`, `IN_STRIPE`, `IN_CENTER`, `OUT_IMG`, `OUT_STRIDE`, `OUT_STRIPE`, `OUT_CENTER`, `OUT_STRIPE_SIZE`.
- Padding and buffering: `BACKGROUND`, `PIXEL_PAD`, `RSB_CFG_0`, `RSB_PAD_VAL`, `MRSB_CFG_0`, `MRSB_PAD_VAL`, `BUF_CFG`.
- AXI/user metadata: `HBW_ARUSER_HI/LO`, `HBW_AWUSER_HI/LO`, `OWM_CFG`.
- Optional mesh processing: `MESH_IMG_START_ADDR_L/H`, `MESH_IMG`, `MESH_STRIDE`, `MESH_STRIPE`, `MESH_CTRL`, `MESH_GH`, `MESH_GV`.

## Control flow
There is no code flow in the header, but the naming strongly suggests this sequence:
1. Fill context and input/output base addresses.
2. Program geometric and format registers describing the input and desired output.
3. Optionally program affine coefficients or mesh parameters depending on mode.
4. Configure completion behavior and AXI user fields.
5. Trigger execution with `mmROT0_DESC_PUSH_DESC`.

`IDLE_STATE` indicates the block may expose readiness information while descriptors are being prepared or debugged.

## Dependencies
- Depends on the top-level rotator block in `rot0_regs.h` for engine-wide controls and error reporting.
- Depends on queue-manager headers such as `rot0_qm_regs.h` when descriptor submission is coordinated with QMAN.
- Depends on MMIO helpers and caller-side knowledge of image format encoding; the file itself does not provide field masks.

## Integration points
- Driver job-submission code can map a user or kernel image-processing request into this register set.
- Completion queue or message infrastructure integrates through `CPL_MSG_*` and top-level rotator completion-queue registers.
- Memory-management and QoS code can attach AXI metadata through the HBW user registers.
- Context tracking likely ties into broader Gaudi2 scheduler/QMAN context IDs.

## Risks
- Source and destination are split across low/high registers; inconsistent writes could corrupt DMA targets.
- The descriptor surface is wide, and there are no field masks here, so consumers must know the exact packed format for geometry/config registers.
- Matrix, trigonometric, and mesh registers imply several operating modes; programming incompatible combinations is a likely runtime failure mode.
- `PUSH_DESC` suggests write-triggered execution, so partially programmed descriptors are a risk if software ordering is wrong.

## Test/build signals
- Build signal: macro-only header that compiles when included by rotator driver code.
- Runtime signal: successful integration would be observed through correct image output, completion signaling, and the absence of top-level `ROT0_ERR_STATUS` faults.
