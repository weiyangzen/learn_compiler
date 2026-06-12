# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_hw_cmdq.h

## Purpose

This header defines the public command queue contract for HiNIC hardware commands. It provides bitfield helpers for CMDQ context, saved header data, and doorbell encoding, plus the buffer, queue, and queue-set structures used by `hinic_hw_cmdq.c` and IO setup code.

## Important APIs/Data Structures

- `struct hinic_cmdq_buf` describes a DMA command buffer with virtual pointer, DMA address, and active size.
- `struct hinic_cmdq` holds one command queue, its WQ pointer, type, wrap bit, lock, completion/error pointer arrays, and doorbell base.
- `struct hinic_cmdqs` owns the DMA pool, saved command WQs, command queue pages, and the `cmdq[]` array.
- `struct hinic_cmdq_ctxt` and `struct hinic_cmdq_ctxt_info` are firmware-facing context records that carry PFNs, CEQ enable/arm bits, function ids, and command queue type.
- Exported declarations cover command-buffer allocation/freeing, direct-response command submission, initialization, and teardown.

## Control Flow

- Initialization code fills `struct hinic_cmdqs`, allocates backing WQs, constructs `struct hinic_cmdq_ctxt`, and writes it to firmware.
- Runtime command callers allocate `struct hinic_cmdq_buf`, fill it, call `hinic_cmdq_direct_resp`, and free it after the response.
- Completion handlers use saved producer-index arrays in `struct hinic_cmdq` to locate synchronous waiters.
- Doorbell helpers encode high producer-index bits, path, command queue type, and DB type for command submission.

## Dependencies

- Includes Linux types, spinlocks, completions, and PCI declarations.
- Depends on `hinic_hw_if.h` for module/function ids and `hinic_hw_wq.h` for command queue WQ/page definitions.
- Its bitfield macros are consumed by `hinic_hw_cmdq.c` and mailbox validation in `hinic_hw_mbox.c`.

## Integration Points

- `hinic_hw_io.h` embeds `struct hinic_cmdqs` inside `struct hinic_func_to_io`.
- `hinic_hw_io.c` passes doorbell areas to `hinic_init_cmdqs`.
- `hinic_hw_mbox.c` validates VF-submitted CMDQ contexts using the PFN and ppf/cmdq fields defined here.
- `hinic_hw_cmdq.c` uses `HINIC_CMDQ_BUF_SIZE` and `HINIC_CMDQ_MAX_DATA_SIZE` to constrain command payloads.

## Risks

- Bitfield masks and shifts are firmware ABI; changing them breaks CMDQ context programming and doorbell writes.
- `HINIC_CMDQ_MAX_DATA_SIZE` reserves 8 bytes for hardware, so callers must not treat the full 2 KB buffer as payload.
- Only `HINIC_CMDQ_SYNC` is currently represented; adding queue types requires auditing array sizing and CEQ dispatch.
- `done` and `errcode` are pointer arrays indexed by WQ producer index, so queue depth and index wrap assumptions must stay aligned.

## Test/Build Signals

- Build signal: this header must remain consistent with command WQE layouts and WQ page types from included headers.
- Static integration signal: users should only submit payloads up to `HINIC_CMDQ_MAX_DATA_SIZE`.
- Runtime signal: successful initialization writes valid `struct hinic_cmdq_ctxt` values and later receives CEQ completions for direct-response commands.
