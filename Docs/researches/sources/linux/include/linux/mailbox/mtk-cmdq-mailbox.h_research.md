# Research: sources/linux/include/linux/mailbox/mtk-cmdq-mailbox.h

## Purpose
Defines the client-visible command packet format for MediaTek GCE/CMDQ mailbox users. The header gives display/media drivers the constants, opcodes, packet layout, and private mailbox metadata needed to build 64-bit CMDQ instructions before submitting them through the generic mailbox framework.

## Important APIs/Data Structures
- `enum cmdq_code` enumerates GCE instruction opcodes for mask, write, poll, jump, wait-for-event, end-of-command, secure read/write, and logic operations.
- `struct cmdq_pkt` tracks the command buffer virtual address, DMA address, occupied size, backing size, and cached `struct cmdq_mbox_priv`.
- `struct cmdq_mbox_priv` carries hardware-specific command encoding metadata: physical-address shift and MM infrastructure offset.
- `struct cmdq_cb_data` reports completion status and the originating packet to callbacks.
- `cmdq_get_mbox_priv()` and `cmdq_get_shift_pa()` retrieve channel-specific command-queue encoding details.

## Control Flow
Consumers request a mailbox channel, call `cmdq_get_mbox_priv()` before emitting instructions, fill a `cmdq_pkt` command buffer with `CMDQ_CODE_*` operations, then transmit the packet through mailbox APIs. The header itself only declares helpers and encodings; command execution and completion happen in the CMDQ mailbox controller and mailbox core.

## Dependencies
Includes `linux/platform_device.h`, `linux/slab.h`, and `linux/types.h`; function prototypes also rely on `struct mbox_chan` from the mailbox subsystem. DMA fields require normal kernel DMA address types.

## Integration Points
Integrates MediaTek CMDQ clients with generic mailbox channels. The packet structure is the contract between CMDQ instruction builders, MediaTek GCE mailbox drivers, and callback code that receives `cmdq_cb_data`.

## Risks
Instruction bit fields are hardware ABI: wrong opcode, event, address shift, or buffer size handling can make the GCE access the wrong register or DMA address. `CMDQ_MAX_EVENT` and WFE option bits must match the target SoC. Callers must not assume a fixed physical-address shift across channels.

## Test/Build Signals
Build coverage comes from MediaTek CMDQ mailbox and client drivers including this header. Runtime signals are successful command completion callbacks, valid DMA command fetches on >32-bit physical-address systems, and absence of mailbox timeout or invalid-event errors.
