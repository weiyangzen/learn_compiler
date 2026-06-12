# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/vpe_6_1_fw_if.h

## Purpose

This header defines the firmware command interface for VPE 6.1. It describes command opcodes, subopcodes, and bitfield helpers used to build command headers for no-op, descriptor, plane configuration, direct/indirect VPEP configuration, indirect buffers, fences/traps, register polling, and related VPE firmware operations.

## Important APIs/Data Structures

- `enum VPE_CMD_OPCODE` assigns opcode values for `NOP`, `VPE_DESC`, `PLANE_CFG`, `VPEP_CFG`, `INDIRECT`, `FENCE`, `TRAP`, `REG_WRITE`, `POLL_REGMEM`, `COND_EXE`, `ATOMIC`, `PRED_EXE`, `COLLAB_SYNC`, and `TIMESTAMP`.
- `VPE_CMD_HEADER(op, subop)` builds the generic command header from opcode and subopcode fields.
- `VPE_DESC_CMD_HEADER(cd)` builds a VPE descriptor header with a command-descriptor field.
- `enum VPE_PLANE_CFG_SUBOP`, plane-count macros, plane address/pitch/viewport masks, and `enum VPE_PLANE_CFG_ELEMENT_SIZE` describe source/destination plane layout and element size.
- `VPE_PLANE_CFG_CMD_HEADER(...)` encodes plane-configuration command headers.
- `enum VPE_VPEP_CFG_SUBOP`, `VPE_DIR_CFG_CMD_HEADER(...)`, and `VPE_IND_CFG_CMD_HEADER(...)` encode direct and indirect VPEP configuration headers.
- `VPE_CMD_INDIRECT_HEADER_VMID(vmid)` and `VPE_CMD_POLL_REGMEM_*` macros encode indirect-buffer VMID and poll-regmem control fields.

## Control Flow

- This file has no executable code. VPE command-building code includes it and uses the macros to pack firmware command dwords.
- A typical command stream starts with an opcode/subopcode header, then appends command-specific payload dwords whose bitfields are constrained by this header's masks and shifts.
- Poll and indirect command flows encode additional control dwords using the specialized macros near the end of the file.

## Dependencies

- The definitions depend on fixed-width integer semantics but otherwise have no direct include dependencies.
- The values must match VPE 6.1 firmware expectations and the firmware binaries declared by the VPE driver.
- Consumers are expected to provide command-buffer storage and handle endian/word ordering consistently with the VPE firmware ABI.

## Integration Points

- The VPE ring and job emission code uses these macros to construct packets that `vpe_v6_1.c` submits to the VPE queue.
- Firmware loading and trap handling in `vpe_v6_1.c` rely on compatible firmware, while this header defines the runtime command protocol used after the engine is running.
- The macros form a private kernel-to-firmware ABI; they are not standalone UAPI but affect userspace-visible VPE operations through driver command submission.

## Risks

- Bitfield macro correctness is critical. For example, a shift/mask mismatch can silently place a field where firmware interprets a different value.
- Command headers do not validate semantic combinations such as plane counts versus subopcodes; higher-level code must ensure valid packet layouts.
- The plane-configuration macro should be audited carefully when used because a wrong source argument in a packed field would affect multi-plane commands.
- Firmware interface drift can break compatibility if firmware binaries expect a different opcode table or field layout.

## Test/Build Signals

- Build signal: command-emission code including this header should compile without missing enum or macro references.
- Runtime signal: VPE ring tests, fence completion, traps, indirect-buffer execution, and plane-processing jobs provide evidence that command packets match firmware expectations.
- Failure signal: VPE traps without fence completion, firmware queue stalls, or malformed-operation errors can indicate packet encoding issues from this interface.
